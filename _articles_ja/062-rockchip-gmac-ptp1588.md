---
title: RockchipGMAC PTP1588:ハードウェアタイムスタンプ、クロック同期とPPS
description: 遅延/オフセットの式をカバーする完全なPTP1588の参照、GMACタイムスタンプは、ptp4l、phc2sys、gPTP、固定/柔軟PPS、RTスレッドおよびLinux 4.19マスターモードパッチを割り当てます。
translation_key: 062-rockchip-gmac-ptp1588
slug: 062-rockchip-gmac-ptp1588
lang: ja
date: '2026-10-18'
author: ArmSoM 編集部 · Rockchip 資料に基づく
category: storage
products: []
tags:
- ArmSoM
- Rockchip
- GMAC
- PTP1588
- PPS
- RK3576
- RK3588
keywords: ArmSoMのRockchipGMAC PTP1588 PPS RK3576 RK3588
excerpt: 遅延/オフセットの式をカバーする完全なPTP1588の参照、GMACタイムスタンプは、ptp4l、phc2sys、gPTP、固定/柔軟PPS、RTスレッドおよびLinux 4.19マスターモードパッチを割り当てます。
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

# RockchipGMAC PTP1588:ハードウェアタイムスタンプ、クロック同期とPPS

## ArmSoM の適用性 {#armsom-applicability}

このドキュメントは、Rockchipプラットフォーム上のイーサネットGMACインターフェイスのPTP1588機能の使用法ガイドを提供します。 この完全な記事は、英語V1.0.0 PDF(16ページ)に従います。 対応する中国語PDFが供給されていません。 中国とロシアは、そのソースの完全な翻訳です。 すべての言語のすべての6つの数字は、図と器械のスクリーンショットは、いくつかの中国のラベルを保持している英語PDFから来ています。

これは ArmSoM プラットフォームのリファレンスであり、ボード検証レポートではありません。以下のソース製品表には SoC がリストされており、カーネル バージョンについては「すべて」と表示されています。これはソースの範囲であり、すべてのカーネルまたは ArmSoM ボードがすべての機能をサポートしているという検証済みの声明ではありません。正確なボード、イーサネット/PHY 配線、SDK/BSP、ドライバ、`clk_ptp_ref`、PPS ピンマルチプレクサ、および利用可能な PTP クロックを確認します。セクション 4 では、RK2118 の RT-Thread について個別に説明します。ハードウェア コマンド、クロック同期、パッチは実行されませんでした。ログ、波形、およびサブマイクロ秒の結果はソースの例であり、ArmSoM の測定値ではありません。

| ソースチップセット | ソースカーネルスコープ |
| --- | --- |
| RK3588, RK3576, RK3568, RK3506, RV1126, RK2118 | ALL |

ソースの問題は、§1.3のIPv6アドレス文字列、§2の`phy2sys`、§2.2、gPTP拡張、および初期の大規模なRMSログ値で単語を記述するCST / UTCを保持しています。 検証済みの構成値として、これらを静かに扱うしないでください。 抽出/レイアウトに限定されるソースページと修正用の編集ノートを参照してください。

[編集メモ](/docs/rockchip-gmac-ptp1588/EDITORIAL-NOTES.md) · [ArmSoM](https://docs.armsom.org/) · [Rockchip Linux](https://github.com/rockchip-linux)

<!-- Source EN PDF p.4, unit 0 -->

## 1. PTP1588の実装原則 {#1-ptp1588-implementation-principle}

<!-- Source EN PDF p.4, unit 1 -->

PTP1588 は、正式にはネットワーク測定および制御システムの Precision Time Protocol 標準として知られており、基本的に分散ネットワーク内のすべてのクロックを最も正確なクロックと同期させる役割を果たします。これは、標準イーサネットまたはその他のマルチキャストをサポートする端末デバイスのクロックをサブマイクロ秒レベルで同期するための、正確な時間プロトコルである PTP (Precision Time Protocol) を定義します。 IEEE の PTP1588 は、NTP が提供するものよりも高いクロック精度を必要とするローカル分散システムで利用されます。 GMAC コントローラーは、PTP1588 バージョン v1 および v2 をサポートします。

<!-- Source EN PDF p.4, unit 2 -->

共通のPTP1588の同時性プロセス遅れの要求応答のメカニズム:

<!-- Source EN PDF p.4, unit 3 -->

### 1.1 遅延応答機構のメッセージ送受信処理 {#11-message-transmission-and-reception-process-for-delay-response-mechanism}

<!-- Source EN PDF p.4, unit 4 -->

![遅延リクエスト応答タイミング図](/assets/localized/figures/en/7119b22d10c59c249e63.webp)

*遅延リクエストとレスポンスのタイミング図 — 英語 PDF、p.4.*

<!-- Source EN PDF p.4, unit 5 -->

1. マスター デバイスは、PTP 同期メッセージをそのすべてのノードに定期的にブロードキャストします。このメッセージは時刻 t1 にマスター デバイスのシステムから送信されます。このパケットが GMII または MII のイーサネット ポートを出る時刻 t1 を記録します。
2. スレーブ デバイスは同期メッセージを受信し、その時間基準を使用して正確な時刻 t2 を取得します。
3. マスターデバイスは、後述のt1情報を含むスレーブデバイスにFollow_upメッセージを送信します。(同期メッセージが正確なメッセージの出発時間を運ぶことができないため、その後のFollow_upメッセージで、同期メッセージの正確な送信タイムスタンプをカプセル化し、スレーブクロックに送出します)。
4. スレーブデバイスは、Delay_Reqメッセージをマスターデバイスに送信し、このパケットがGMIIまたはMIIインターフェイスを離れるときに正確な時刻t3を記録します。
5. マスター デバイスはメッセージを受信し、メッセージがシステムに入ったときの正確な時刻 t4 を取得します。
6. マスターデバイスは、Delay_Respメッセージのスレーブデバイスにt4情報を送信します。
7. スレーブ デバイスは、t1、t2、t3、および t4 の 4 つの値を使用して、ローカル タイミング基準をマスター デバイスのタイミング基準と同期させます。

<!-- Source EN PDF p.5, unit 12 -->

### 1.2 クロックスキューとネットワーク遅延 {#12-clock-skew--network-latency}

<!-- Source EN PDF p.5, unit 13 -->

offset : Clock Skew (マスターとスレーブのクロックには時間差があり、その偏差値がオフセットとなります)

<!-- Source EN PDF p.5, unit 14 -->

遅延 : ネットワーク遅延 (ネットワーク内のメッセージの送信によって引き起こされる遅延)

<!-- Source EN PDF p.5, unit 15 -->

スレーブ クロックは、4 つの正確なタイムスタンプ t1、t2、t3、t4 を通じてマスター/スレーブ クロック スキュー オフセットと送信遅延を取得できます。

<!-- Source EN PDF p.5, unit 16 -->

![遅延およびオフセット式](/docs/rockchip-gmac-ptp1588/assets/en-p05-figure1.webp)

*遅延とオフセットの式 — 英語 PDF、p.5.*

```text
delay  = ((t2 - t1) + (t4 - t3)) / 2
offset = ((t2 - t1) - (t4 - t3)) / 2
```

<!-- Source EN PDF p.5, unit 17 -->

スレーブ クロックがオフセットと遅延を取得した後、ローカル クロックを修正することで時刻を同期できます。

<!-- Source EN PDF p.5, unit 18 -->

### 1.3 PTPメッセージ {#13-ptp-messages}

<!-- Source EN PDF p.5, unit 19 -->

IPv4 上の PTP パケット

<!-- Source EN PDF p.5, unit 20 -->

IP マルチキャスト アドレス (IEEE 1588 バージョン 1)、許可されるマルチキャスト IPv4 アドレス:

- `224.0.1.129`
- `224.0.1.130`
- `224.0.1.131`
- `224.0.1.132`

<!-- Source EN PDF p.6, unit 22 -->

IP マルチキャスト アドレス (IEEE 1588 バージョン 2):

- PTP プライマリマルチキャストアドレス: `224.0.1.129`
- PTP P遅延マルチキャスト アドレス: `224.0.0.107`

IPv6 上の PTP フレーム — ソースには次の 16 進文字列がリストされています。

- PTP プライマリマルチキャストアドレス: `FF0x:0:0:0:0:0:0:0:0:181`
- PTP P遅延マルチキャスト アドレス: `FF02:0:0:0:0:0:0:0:0:6B`

<!-- Source EN PDF p.6, unit 23 -->

イーサネット上の PTP パケット

<!-- Source EN PDF p.6, unit 24 -->

すべての PTP メッセージは、次のマルチキャスト アドレスのいずれかを使用できます。

- `01-1B-19-00-00-00`
- `01-80-C2-00-00-0E`

<!-- Source EN PDF p.6, unit 25 -->

### 1.4 GMAC PTP1588の働く原則 {#14-gmac-ptp1588-working-principle}

<!-- Source EN PDF p.6, unit 26 -->

GMAC PTP1588のシステムタイムジェネレータモジュールは、\*GMII/RMIIインターフェイスに送信または受信したイーサネットデータパケットのスナップショット(タイムスタンプ)をキャプチャするためのソースである参照クロック(`clk_ptp_ref`)を使用して更新されます。

<!-- Source EN PDF p.6, unit 27 -->

システム時間は、レジスタ `MAC_System_Time_Seconds` と `MAC_System_Time_Nanoseconds` に存在する 2 つの部分で構成され、ナノ秒フィールドは次の 2 つのモードをサポートします。

<!-- Source EN PDF p.6, unit 28 -->

デジタル ロールオーバー モード: このモードでは、ナノ秒フィールドの最大値は `0x3B9A_C9FF`、つまり (10^9-1) ナノ秒です。

<!-- Source EN PDF p.6, unit 29 -->

バイナリ ロールオーバー モード: このモードでは、ナノ秒フィールドが反転し、ビットあたり約 0.466 ns の精度で `0x7FFF_FFFF` の後にフィールドがインクリメントされます。

<!-- Source EN PDF p.6, unit 30 -->

システム時刻は、`TSUPDT` ビットを設定することで更新されます。これには、設定する前に、`MAC_System_Time_Seconds_Update` および `MAC_System_Time_Nanoseconds_Update` レジスタに指定された値を加算または減算する必要があります。

<!-- Source EN PDF p.6, unit 31 -->

システム時刻のみを更新する場合、この方法ではジッタ誤差が比較的大きくなるため、より正確な時刻更新方法が提供されます。

<!-- Source EN PDF p.7, unit 32 -->

![GMACシステムタイムアキュメンテーションと増分レジスタ](/docs/rockchip-gmac-ptp1588/assets/en-p07-figure1.webp)

*GMAC システム時間アキュムレータおよびインクリメント レジスタ — 英語 PDF、p.7.*

<!-- Source EN PDF p.7, unit 33 -->

上記の図のように、GMAC PTP1588のシステム時間を修正する方法では、マスタークロック(IEEE 1588-2002)のクロック(`clk_ptp_ref`)の周波数オフセットまたは周波数ドリフトが期限に補正されます。 これにより、線形時間を維持し、PTP同期メッセージ間隔間の参照時間における大幅な変化(または大きめのジッタ)を導入しないことができます。 この方法では、アセンブルレジスタの内容を上図に示すように追加レジスタの内容を付加し、アセンブリが生成したアライドマテリアルは、システムタイムカウンターを増加させるパルスとして使用されます。 蓄積装置は、高精度周波数乗数や分数で動作する32ビットレジスタです。

<!-- Source EN PDF p.7, unit 34 -->

一般に、ここではデフォルトの加算値が設定されます。たとえば、`0x80000000` に設定されるため、2 `clk_ptp_ref` クロック サイクルごとに 32 ビット アキュムレータがオーバーフローします。図から、アキュムレータがオーバーフローすると、サブ秒レジスタが `incr_sub_sec` レジスタの構成単位だけ増加することがわかります。100M クロックの場合、ここで `MAC_Sub_Second_Increment` レジスタ値はクロック サイクルの 2 倍に設定する必要があります: `0x14`;もちろん、これはデジタル モードの場合であり、バイナリ モードの場合は変換が必要です。デジタル モードでは、`0x3B9A_C9FF` まで増加すると、対応する第 2 レジスタ値が 1 増加し、時間が 1 秒ずつ蓄積されたことを示します。バイナリモードの場合、`0x7FFF_FFFF` まで増加すると、第 2 レジスタの値が 1 増加します。

<!-- Source EN PDF p.8, unit 35 -->

PTP1588の同期を実行するとき、各`clk_ptp_ref`のクロック サイクルで、addendのレジスタの値は、アセンドレジスタに追加され、addendレジスタ値を変更することにより、Sub-secondの蓄積は影響を受けており、単にptp時計を修正すると考えることができ、最終的にシステム時間の変更に影響を与えます。ソフトウェアは同期メッセージに従って周波数を計算し、それに応じてaddend addendのレジスタを更新しなければなりません。

<!-- Source EN PDF p.8, unit 36 -->

### 1.5 GMAC PTP1588 タイムスタンプ取得 {#15-gmac-ptp1588-timestamp-acquisition}

<!-- Source EN PDF p.8, unit 37 -->

PTP1588遅延応答メカニズムのメッセージ送信と受信プロセスの観点から、ネットワークカードにメッセージが送信され、受信されたときに正確な時刻を取得することは重要なことです。ハードウェア実装では、GMACは、ネットワークパケットを送受信する時に指定されたメモリに送信および受信する瞬間のシステムタイムスタンプデータを保存し、この指定されたメモリは、次のtx記述子などのデータパケットに対応する伝送および受信記述子です。

<!-- Source EN PDF p.8, unit 38 -->

![TX記述子タイムスタンプレイアウト](/docs/rockchip-gmac-ptp1588/assets/en-p08-figure1.webp)

*TX 記述子タイムスタンプのレイアウト — 英語 PDF、p.8.*

| 記述語 | ビット | 意味 |
| --- | --- | --- |
| TDES0 | 31:0 | タイムスタンプが低い |
| TDES1 | 31:0 | タイムスタンプ高 |
| TDES2 | 31:0 | 予約済み |
| TDES3 | 31 | OWN |
| TDES3 | 30:0 | ステータス[30:0] |

<!-- Source EN PDF p.8, unit 39 -->

コードスニペット:

<!-- Source EN PDF p.8, unit 40 -->

```c
static inline void dwmac4_get_timestamp(void *desc, u32 ats, u64 *ts)
{
    struct dma_desc *p = (struct dma_desc *)desc;
    u64 ns;
    ns = le32_to_cpu(p->des0);
    /* convert high/sec time stamp value to nanosecond */
    ns += le32_to_cpu(p->des1) * 1000000000ULL;
    *ts = ns;
}
```

<!-- Source EN PDF p.8, unit 41 -->

ハードウェアが受信および送信中にタイムスタンプを保存するメッセージのタイプは、`MAC_Timestamp_Control` レジスタに設定する必要があります。

<!-- Source EN PDF p.9, unit 42 -->

## 2. PTP1588のテスト {#2-ptp1588-testing}

<!-- Source EN PDF p.9, unit 43 -->

ethtool を使用してハードウェア タイムスタンプがサポートされているかどうかを確認します。ハードウェア タイムスタンプをサポートするには、パラメータ リストに以下を含める必要があります。

<!-- Source EN PDF p.9, unit 44 -->

- `SOF_TIMESTAMPING_RAW_HARDWARE`

<!-- Source EN PDF p.9, unit 45 -->

- `SOF_TIMESTAMPING_TX_HARDWARE`

<!-- Source EN PDF p.9, unit 46 -->

- `SOF_TIMESTAMPING_RX_HARDWARE`

<!-- Source EN PDF p.9, unit 47 -->

```text
root@linaro-alip:/# ethtool -T eth0
Time stamping parameters for eth0:
Capabilities:
        hardware-transmit (SOF_TIMESTAMPING_TX_HARDWARE)
        software-transmit (SOF_TIMESTAMPING_TX_SOFTWARE)
        hardware-receive (SOF_TIMESTAMPING_RX_HARDWARE)
        software-receive (SOF_TIMESTAMPING_RX_SOFTWARE)
        software-system-clock (SOF_TIMESTAMPING_SOFTWARE)
        hardware-raw-clock (SOF_TIMESTAMPING_RAW_HARDWARE)
PTP Hardware Clock: 0
Hardware Transmit Timestamp Modes:
        off
        on
Hardware Receive Filter Modes:
        none
        all
        ptpv1-l4-event
        ptpv1-l4-sync
        ptpv1-l4-delay-req
        ptpv2-l4-event
        ptpv2-l4-sync
        ptpv2-l4-delay-req
        ptpv2-event
        ptpv2-sync
```

<!-- Source EN PDF p.9, unit 48 -->

一般的なテスト ソフトウェアには、Linuxptp によって提供される ptp4l、phy2sys が含まれます。ptp4l は、ハードウェア タイムスタンプを介して PTP ハードウェア クロックをマスター クロックと同期するか、ソフトウェア タイムスタンプを介してシステム クロックをマスター クロックと同期します。 phc2sys は、システム クロックとネットワーク カード ハードウェア クロックの間の同期を実現します (ハードウェア タイムスタンプ モードのみ)。他のテスト ソフトウェアには ptpd2 などが含まれます。

<!-- Source EN PDF p.9, unit 49 -->

### 2.1 ptp4l テスト {#21-ptp4l-testing}

<!-- Source EN PDF p.9, unit 50 -->

スレーブ:

<!-- Source EN PDF p.9, unit 51 -->

```text
ptp4l -i eth0 -m -H -s
```

<!-- Source EN PDF p.9, unit 52 -->

マスター:

<!-- Source EN PDF p.10, unit 53 -->

```text
ptp4l -i eth0 -m -H
```

<!-- Source EN PDF p.10, unit 54 -->

```text
ptp4l[420.071]: selected /dev/ptp0 as PTP clock
ptp4l[420.077]: port 1 (eth0): new foreign master 54e1ad.fffe.dfa454-1
ptp4l[424.077]: selected best master clock 54e1ad.fffe.dfa454
ptp4l[424.078]: port 1 (eth0): LISTENING to UNCALIBRATED on RS_SLAVE
ptp4l[425.084]: master offset -1466 s2 freq -20216 path delay 13117
ptp4l[425.084]: port 1 (eth0): UNCALIBRATED to SLAVE on MASTER_CLOCK_SELECTED
ptp4l[426.084]: master offset -6 s2 freq -19196 path delay 13117
ptp4l[427.085]: master offset 491 s2 freq -18701 path delay 13020
ptp4l[428.084]: master offset 330 s2 freq -18714 path delay 13026
ptp4l[429.084]: master offset 365 s2 freq -18580 path delay 13041
ptp4l[430.084]: master offset 116 s2 freq -18720 path delay 13050
ptp4l[431.084]: master offset 30 s2 freq -18771 path delay 13041
ptp4l[432.084]: master offset 24 s2 freq -18768 path delay 13032
ptp4l[433.084]: master offset 29 s2 freq -18756 path delay 13032
ptp4l[434.084]: master offset 39 s2 freq -18737 path delay 13032
ptp4l[435.084]: master offset -71 s2 freq -18836 path delay 13032
ptp4l[437.085]: master offset 201 s2 freq -18585 path delay 13015
ptp4l[438.085]: master offset -70 s2 freq -18796 path delay 13021
ptp4l[439.085]: master offset -30 s2 freq -18777 path delay 13041
ptp4l[440.085]: master offset 29 s2 freq -18727 path delay 13032
ptp4l[441.085]: master offset -41 s2 freq -18788 path delay 13037
ptp4l[442.085]: master offset -61 s2 freq -18820 path delay 13037
ptp4l[443.085]: master offset 54 s2 freq -18723 path delay 13007
ptp4l[444.085]: master offset -31 s2 freq -18792 path delay 13007
ptp4l[445.085]: master offset -6 s2 freq -18777 path delay 13007
ptp4l[446.085]: master offset 61 s2 freq -18711 path delay 13045
ptp4l[447.085]: master offset -89 s2 freq -18843 path delay 13045
ptp4l[448.085]: master offset 41 s2 freq -18740 path delay 13030
ptp4l[449.085]: master offset -4 s2 freq -18772 path delay 13030
ptp4l[450.085]: master offset -47 s2 freq -18817 path delay 13023
ptp4l[451.085]: master offset 5 s2 freq -18779 path delay 13026
ptp4l[452.085]: master offset 55 s2 freq -18727 path delay 13026
ptp4l[453.085]: master offset 93 s2 freq -18673 path delay 13023
ptp4l[454.085]: master offset -57 s2 freq -18795 path delay 13023
ptp4l[455.086]: master offset -32 s2 freq -18787 path delay 13023
ptp4l[456.085]: master offset 33 s2 freq -18732 path delay 13023
ptp4l[457.086]: master offset -26 s2 freq -18781 path delay 13037
ptp4l[458.086]: master offset -55 s2 freq -18817 path delay 13026
ptp4l[459.086]: master offset -5 s2 freq -18784 path delay 13026
ptp4l[460.086]: master offset -33 s2 freq -18813 path delay 13024
```

<!-- Source EN PDF p.10, unit 55 -->

マスター オフセットは、マスター エンドポイントとスレーブ エンドポイント間の時間差を示します。単位はナノ秒 (ns) です。 s0 、 s1 、 s2 は 1588 プロトコルのさまざまな状態を表します。ここで、 s0 はロックされていないことを意味し、 s1 は同期中を意味し、 s2 はロックされていることを意味します。 freq はクロックの周波数調整を 10 億分の 1 (ppb) 単位で表し、パス遅延はマスター クロックから送信される同期メッセージの予想遅延をナノ秒単位で表します。これは E2E または P2P 方式で測定できます (E2E がデフォルトです)。

<!-- Source EN PDF p.11, unit 56 -->

### 2.2 システムクロックの同期 {#22-synchronize-system-clocks}

<!-- Source EN PDF p.11, unit 57 -->

ネットワーク カードのクロックをオペレーティング システムと同期します。

<!-- Source EN PDF p.11, unit 58 -->

マスタークロック

<!-- Source EN PDF p.11, unit 59 -->

```text
sudo phc2sys -m -s CLOCK_REALTIME -c end0 -w &
sudo ptp4l -i end0 -m -H
```

<!-- Source EN PDF p.11, unit 60 -->

スレーブクロック

<!-- Source EN PDF p.11, unit 61 -->

```text
phc2sys -m -s eth0 -c CLOCK_REALTIME -w --step_threshold=1 &
ptp4l -i eth0 -m -H -s
```

<!-- Source EN PDF p.11, unit 62 -->

同期前の両方のボードの時間:

<!-- Source EN PDF p.11, unit 63 -->

```text
root@linaro-alip:/# date
July 8, 2024, Monday, 19:48:25 CST
root@buildroot:/# date
Thu Jan 1 00:14:02 UTC 1970
```

<!-- Source EN PDF p.11, unit 64 -->

同期後の両方のボードの時刻 (中国標準時 CST は協定世界時 UTC からちょうど 8 タイムゾーン遅れています): ソースの「後ろ」という表現は以下の例と矛盾します。これは原因となる問題として保持され、サイレントに修正されることはありません。

<!-- Source EN PDF p.11, unit 65 -->

```text
root@linaro-alip:/# date
July 8, 2024, Monday, 19:51:52 CST
root@buildroot:/# date
Mon Jul 8 11:51:52 UTC 2024
```

<!-- Source EN PDF p.11, unit 66 -->

### 2.3 gPTPのテスト {#23-gptp-testing}

<!-- Source EN PDF p.11, unit 67 -->

gPTPは、一般的な正確な時間プロトコルの略語で、802.1ASとも呼ばれるPTPプロトコルの派生物です。 gPTPの目的は、ローカルエリアネットワーク内のすべてのノードが完全に同期されていることを確認することです。 gPTPプロトコルはL2層伝播に基づいており、これはローカルエリアネットワーク内でのみ宣伝できる特性を決定します。

<!-- Source EN PDF p.11, unit 68 -->

スレーブ:

<!-- Source EN PDF p.11, unit 69 -->

```text
ptp4l -i eth0 -m -H -f ./gPTP.cfg --step_threshold=1 -s
```

<!-- Source EN PDF p.11, unit 70 -->

マスター:

<!-- Source EN PDF p.11, unit 71 -->

```text
ptp4l -i end0 -m -H -f ./gPTP.cfg --step_threshold=1
```

<!-- Source EN PDF p.12, unit 73 -->

```text
ptp4l[196.636]: selected /dev/ptp0 as PTP clock -f gPTP.cfg --step_threshold=1 -s
ptp4l[196.670]: port 1 (eth0): INITIALIZING to LISTENING on INIT_COMPLETE
ptp4l[196.671]: port 0 (/var/run/ptp4l): INITIALIZING to LISTENING on INIT_COMPLETE
ptp4l[196.671]: port 0 (/var/run/ptp4lro): INITIALIZING to LISTENING on INIT_COMPLETE
ptp4l[200.262]: port 1 (eth0): new foreign master 9ae370.fffe.1cb4e0-1
ptp4l[200.547]: selected local clock 568583.fffe.b70879 as best master
ptp4l[202.262]: selected best master clock 9ae370.fffe.1cb4e0
ptp4l[202.262]: port 1 (eth0): LISTENING to UNCALIBRATED on RS_SLAVE
ptp4l[202.942]: port 1 (eth0): UNCALIBRATED to SLAVE on MASTER_CLOCK_SELECTED
ptp4l[203.568]: rms 853264659523145600 max 1706529319046291712 freq -4554 +/- 1736 delay 15780 +/- 0
ptp4l[204.570]: rms 305 max 360 freq -5595 +/- 53 delay 15780 +/- 0
ptp4l[205.571]: rms 205 max 290 freq -5713 +/- 37 delay 15770 +/- 0
ptp4l[206.573]: rms 53 max 129 freq -5592 +/- 58 delay 15769 +/- 0
ptp4l[207.574]: rms 46 max 85 freq -5572 +/- 63 delay 15765 +/- 0
ptp4l[208.576]: rms 62 max 115 freq -5510 +/- 73 delay 15765 +/- 0
ptp4l[209.577]: rms 52 max 95 freq -5502 +/- 66 delay 15765 +/- 0
ptp4l[210.579]: rms 49 max 75 freq -5545 +/- 66 delay 15765 +/- 0
ptp4l[211.580]: rms 56 max 115 freq -5506 +/- 75 delay 15765 +/- 0
ptp4l[212.582]: rms 42 max 65 freq -5552 +/- 53 delay 15765 +/- 0
ptp4l[213.584]: rms 53 max 114 freq -5553 +/- 72 delay 15774 +/- 0
ptp4l[214.585]: rms 51 max 106 freq -5513 +/- 66 delay 15774 +/- 0
ptp4l[215.587]: rms 59 max 74 freq -5552 +/- 81 delay 15774 +/- 0
ptp4l[216.588]: rms 57 max 96 freq -5503 +/- 71 delay 15764 +/- 0
ptp4l[217.590]: rms 50 max 99 freq -5566 +/- 62 delay 15779 +/- 0
ptp4l[218.591]: rms 68 max 101 freq -5538 +/- 93 delay 15779 +/- 0
ptp4l[219.593]: rms 66 max 106 freq -5538 +/- 91 delay 15774 +/- 0
ptp4l[220.595]: rms 56 max 106 freq -5551 +/- 78 delay 15774 +/- 0
ptp4l[221.596]: rms 55 max 84 freq -5575 +/- 72 delay 15784 +/- 0
ptp4l[222.598]: rms 36 max 71 freq -5539 +/- 47 delay 15789 +/- 0
ptp4l[223.599]: rms 53 max 76 freq -5561 +/- 74 delay 15784 +/- 0
ptp4l[224.601]: rms 65 max 116 freq -5533 +/- 87 delay 15784 +/- 0
ptp4l[225.602]: rms 64 max 136 freq -5577 +/- 86 delay 15784 +/- 0
ptp4l[226.604]: rms 66 max 136 freq -5538 +/- 88 delay 15784 +/- 0
ptp4l[227.606]: rms 46 max 61 freq -5553 +/- 63 delay 15779 +/- 0
ptp4l[228.607]: rms 58 max 139 freq -5547 +/- 80 delay 15779 +/- 0
ptp4l[229.609]: rms 42 max 61 freq -5553 +/- 58 delay 15779 +/- 0
```

<!-- Source EN PDF p.12, unit 74 -->

ここでは、より滑らかに表現するために、オフセットの二乗平均平方根 (RMS) 表示が使用されています。

<!-- Source EN PDF p.12, unit 75 -->

## 3. . PPSの {#3-pps}

<!-- Source EN PDF p.12, unit 76 -->

### 3.1 固定 PPS {#31-fixed-pps}

<!-- Source EN PDF p.12, unit 77 -->

PPS: 1 秒あたりのパルス数。デフォルトでは、GMAC は固定パルス/秒出力モードで動作し、1 秒間隔を示します。 PPS 出力の周波数は、`MAC_PPS_Control` レジスタの `PPSCTRL0` フィールドを設定することで変更できます。このモードでは、iomux が適切に設定されている限り、PPS パルス出力信号をテストできます。 `PPSCTRL` のデフォルト値は 0000 で、PPS は 1 秒あたり 1 パルスを出力し、パルス幅は 1 `clk_ptp_ref` サイクルです。

<!-- Source EN PDF p.13, unit 79 -->

![PPS残留ジッタのソースオシロスコープキャプチャ](/docs/rockchip-gmac-ptp1588/assets/en-p13-figure1.webp)

*PPS 残留ジッターのソース オシロスコープ キャプチャ — 英語 PDF、p.13.*

<!-- Source EN PDF p.13, unit 80 -->

上記の図から、PTP1588による同期後、PPS信号は2つのデバイスで出力され、一度にオシロスコープで見られるように、ジッタ残渣時間を展示し、基本的にはptp4lによってテストされたマスターオフセット時間差の結果と一致しています。

<!-- Source EN PDF p.13, unit 81 -->

### 3.2 バイナリモード対. デジタルモード {#32-binary-mode-vs-digital-mode}

<!-- Source EN PDF p.13, unit 82 -->

前のセクションでは、これら 2 つのモードではシステム時間の更新に違いがあること、および PPS 出力の場合、周波数とデューティ サイクルがこれらのモード間で異なることについて説明しました。 他の値 `PPSCTRL` の場合、PPS 出力は次の周波数のクロックを生成します。

<!-- Source EN PDF p.13, unit 83 -->

| PPSCTRL | バイナリロールオーバーモード | デジタルロールオーバーモード |
| --- | --- | --- |
| 0001 | 2Hz | 1Hz |
| 0010 | 4Hz | 2Hz |
| 0011 | 8Hz | 4Hz |
| 0100 | 16Hz | 8Hz |
| ... | ... | ... |
| 1111 | 32.768KHz | 16.384KHz |

<!-- Source EN PDF p.14, unit 89 -->

バイナリ フリップ モードでは、PPS 出力 (`ptp_pps_o`) のデューティ サイクルはこれらの周波数で 50% になります。

<!-- Source EN PDF p.14, unit 90 -->

デジタルフリップモードでは、PPS出力周波数は平均です。 実際のクロック周波数は毎秒同期して変化します。 たとえば:

<!-- Source EN PDF p.14, unit 91 -->

`PPSCTRL` = 0001 の場合、PPS (1 Hz) の Low 期間は 537 ミリ秒、High 期間は 463 ミリ秒です。

<!-- Source EN PDF p.14, unit 92 -->

`PPSCTRL` = 0010 の場合、PPS (2 Hz) は次のシーケンスになります。デューティ サイクル 50%、周期 537 ミリ秒のクロック、2 番目のクロックの周期は 463 ミリ秒 (最低 268 ミリ秒、最高 195 ミリ秒) です。

<!-- Source EN PDF p.14, unit 93 -->

`PPSCTRL` = 0011 の場合、PPS (4 Hz) は次のシーケンスになります。デューティ サイクル 50%、周期 268 ミリ秒の 3 つのクロック、4 番目のクロックの周期は 195 ミリ秒 (最低 134 ミリ秒、最高 61 ミリ秒) です。

<!-- Source EN PDF p.14, unit 94 -->

したがって、デジタルモードでは、PPS の出力周期は一定ではありません。均一な周期出力が必要な場合は、バイナリ モードで設定する必要があります。

<!-- Source EN PDF p.14, unit 95 -->

`PPSCTRL` >= 1 の場合、PPS 信号はロー レベルから始まり、立ち下がりエッジに揃えられることに注意してください。

<!-- Source EN PDF p.14, unit 96 -->

![源の波形はPPSの低下の端の直線を示す](/docs/rockchip-gmac-ptp1588/assets/en-p14-figure1.webp)

*PPS 立下りエッジ アライメントを示すソース波形 — 英語 PDF、p.14.*

<!-- Source EN PDF p.15, unit 97 -->

### 3.3 フレックス PPS {#33-flex-pps}

<!-- Source EN PDF p.15, unit 98 -->

固定秒数でパルスを出力する固定 PPS と比較して、フレックス PPS は開始時間、デューティ サイクル、周波数などの出力オプションをより柔軟に選択できます。

<!-- Source EN PDF p.15, unit 99 -->

PPS を有効にする:

<!-- Source EN PDF p.15, unit 100 -->

```text
echo "0 0 0 1 1" > /sys/class/ptp/ptp0/period
```

<!-- Source EN PDF p.15, unit 101 -->

あるいは、PPS 開始時間を 100 秒などに設定することもできます。

<!-- Source EN PDF p.15, unit 102 -->

```text
echo "0 100 0 1 1" > /sys/class/ptp/ptp0/period
```

<!-- Source EN PDF p.15, unit 103 -->

2 つのデバイスの時刻を同期した後、PPS の実行を開始します

<!-- Source EN PDF p.15, unit 104 -->

バックグラウンドで ptp4l を実行します。

<!-- Source EN PDF p.15, unit 105 -->

```text
ptp4l -i eth0 -m -H &
ptp4l -i eth0 -m -H -s &
```

<!-- Source EN PDF p.15, unit 106 -->

PPS を同時に (たとえば 200 秒) に開始することに同意し、両方のマシンにそれぞれ入力します。

<!-- Source EN PDF p.15, unit 107 -->

```text
echo "0 200 0 1 1" > /sys/class/ptp/ptp0/period
```

<!-- Source EN PDF p.15, unit 108 -->

両方のデバイスの PPS 信号は同じオシロスコープに出力され、GMAC システム時間が 200 秒に等しい場合、PPS 信号は同時に出力されます。 2 つの間のジッター時間の測定値は 100 ns レベルであり、ptp4l のテスト データと一致しています。

<!-- Source EN PDF p.15, unit 109 -->

### 3.4 PPSをサポートするチップ {#34-chips-supporting-pps}

<!-- Source EN PDF p.15, unit 110 -->

現在、PTP1588をサポートするチップの中には、RK3568とRV1126以外のチップがPPS機能をサポートしている。

<!-- Source EN PDF p.15, unit 111 -->

## 4. RT スレッドの PTP1588 機能 {#4-ptp1588-functionality-under-rt-thread}

<!-- Source EN PDF p.15, unit 112 -->

Linux に加えて、PTP1588 の機能も RT-Thread でサポートできます。たとえば、RK2118 チップは RT-Thread を使用します。

<!-- Source EN PDF p.16, unit 113 -->

## 5. .. 共通課題 {#5-common-issues}

<!-- Source EN PDF p.16, unit 114 -->

### 5.1 送信タイムアウト {#51-tx-timeout}

<!-- Source EN PDF p.16, unit 115 -->

「tx タイムスタンプのポーリング中にタイムアウトしました」というエラーが発生する ptp4l の特定のバージョンでは、ptp4l.conf ファイルの tx_timestamp_timeout パラメータを 400 に変更できます。次に、-f フラグを使用して変更した ptp4l.conf 構成ファイルを指定するか、次のコマンドを使用して直接構成します。

<!-- Source EN PDF p.16, unit 116 -->

```text
--tx_timestamp_timeout=400
```

<!-- Source EN PDF p.16, unit 117 -->

### 5.2 4.19 カーネルはマスター モードをサポートしていません {#52-419-kernel-does-not-support-master-mode}

<!-- Source EN PDF p.16, unit 118 -->

パッチを適用します:

<!-- Source EN PDF p.16, unit 119 -->

```diff
diff --git a/drivers/net/ethernet/stmicro/stmmac/stmmac_main.c b/drivers/net/ethernet/stmicro/stmmac/stmmac_main.c
index 0511062a9e0d..1e6078a17511 100644
--- a/drivers/net/ethernet/stmicro/stmmac/stmmac_main.c
+++ b/drivers/net/ethernet/stmicro/stmmac/stmmac_main.c
@@ -644,7 +644,8 @@ static int stmmac_hwtstamp_set(struct net_device *dev, struct ifreq *ifr)
 			config.rx_filter = HWTSTAMP_FILTER_PTP_V2_EVENT;
 			ptp_v2 = PTP_TCR_TSVER2ENA;
 			snap_type_sel = PTP_TCR_SNAPTYPSEL_1;
-			ts_event_en = PTP_TCR_TSEVNTENA;
+			if (priv->synopsys_id < DWMAC_CORE_4_10)
+				ts_event_en = PTP_TCR_TSEVNTENA;
 			ptp_over_ipv4_udp = PTP_TCR_TSIPV4ENA;
 			ptp_over_ipv6_udp = PTP_TCR_TSIPV6ENA;
 			ptp_over_ethernet = PTP_TCR_TSIPENA;
```

{% endraw %}
