---
title: 'Rockchip MPP 開発リファレンス: メディア フレームワーク、コーデック API、メモリ、およびデバッグ'
description: フレームワーク、MPI、メモリ管理、デコード、エンコード、パラメータ テーブル、デモ、ビルド、およびオリジナルの図とコードを含む FAQ を網羅する完全な MPP V1.4.2 リファレンス。
translation_key: 089-rockchip-mpp
slug: 089-rockchip-mpp
lang: ja
date: '2026-10-21'
author: ArmSoM 編集部 · Rockchip 資料に基づく
category: camera
reference_products:
- Sige7
- Sige7S
- Sige5
- CM7S
- CM5
- AIM7
- Sige3
- Sige1
- CM3
- AIM3
- AIM5
- LM7
- W3
- KVM
products: []
tags:
- Rockchip
- MPP
- MPI
- コーデック
- Linux
keywords: ArmSoM Rockchip MPP MPI H.264 H.265
excerpt: フレームワーク、MPI、メモリ管理、デコード、エンコード、パラメータ テーブル、デモ、ビルド、およびオリジナルの図とコードを含む FAQ を網羅する完全な MPP V1.4.2 リファレンス。
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

# Rockchip MPP 開発リファレンス: メディア フレームワーク、コーデック API、メモリ、およびデバッグ

## ArmSoM の適用性とソース {#armsom-applicability-and-source}

これは Rockchip プラットフォームのリファレンスであり、ArmSoM テスト レポートではありません。ソースは MPP 開発ガイド V1.4.2: 中国語 53 ページ、英語 57 ページです。中国語は中国の情報源に従います。英語は英語のソースに従い、完全にロシア語とドイツ語に翻訳されています。中国語では中国独自の数字が使用されます。英語、ロシア語、ドイツ語では英語オリジナルの図を使用しています。ソース SoC リスト、Android/Linux 環境、機能範囲は以下に示されていますが、特定の ArmSoM ボードに対する SDK/BSP とカーネルの組み合わせは指定されていません。コーデック ハードウェア、カーネル ドライバー、MPP バージョン、フォーマット サポート、ビルド環境を確認します。すべてのログ、速度、フレーム レート、メモリの数値はソースの例です。コードは実行されず、ハードウェア テストも実行されませんでした。

編集上の注意: これは、検証された実行可能な修正ではなく、ソースの例を保持します。ソースには、競合するプラットフォーム/形式のリスト、疑わしい列挙句読点およびパラメータの説明が含まれています。コマンドや設定をコピーする前に、編集ノートと実際の SDK を確認してください。

[編集メモ](/docs/rockchip-mpp/EDITORIAL-NOTES.md) · [ArmSoM ドキュメント](https://docs.armsom.org/)


<!-- source: EN PDF p6; unit 0 -->

## 1 円 MPPの紹介 {#1-introduction-to-mpp}

<!-- source: EN PDF p6; unit 1 -->

### 1.1 概要 {#11-overview}

<!-- source: EN PDF p6; unit 2 -->

Rockchip が提供する Media Process Platform (MPP) は、Rockchip チップ シリーズ用の総合メディア処理ソフトウェア プラットフォームです。アプリケーションの場合、MPP プラットフォームはチップに関連する複雑な下位レベルの処理を保護します。その目的は、異なるチップ間の違いを保護し、統一されたメディア プロセス インターフェイス (MPI) をユーザーに提供することです。 MPP が提供する機能は次のとおりです。

<!-- source: EN PDF p6; unit 3 -->

ビデオデコード

<!-- source: EN PDF p6; unit 4 -->

H.265/H.264/H.263/AV1/VP9/VP8/AVS2/AVS/AVS+ /MPEG-4/MPEG-2/MPEG-1/VC1/MJPEG

<!-- source: EN PDF p6; unit 5 -->

ビデオエンコーディング

<!-- source: EN PDF p6; unit 6 -->

H.265/H.264/VP8/MJPEG

<!-- source: EN PDF p6; unit 7 -->

ビデオ処理

<!-- source: EN PDF p6; unit 8 -->

ビデオコピー、ズーム、色空間変換、フィールドビデオデインターリーブ（デインターレース）

<!-- source: EN PDF p6; unit 9 -->

### 1.2 システムの枠組み {#12-system-framework}

<!-- source: EN PDF p6; unit 10 -->

システム アーキテクチャにおける MPP プラットフォームの階層図を以下に示します。

<!-- source: EN PDF p7; unit 11 -->

![オリジナルテクニカルフィギュア、英語PDFページ 7](/docs/rockchip-mpp/assets/en-p007-figure-01.webp)

<!-- source: EN PDF p7; unit 12 -->

図1 MPPシステムの枠組み

<!-- source: EN PDF p7; unit 13 -->

ハードウェア層

<!-- source: EN PDF p7; unit 14 -->

ハードウェア層は、Rockchip プラットフォームに基づくビデオ エンコードおよびデコードのハードウェア アクセラレータ モジュールであり、vdpu、vepu、rkvdec、rkvenc、およびさまざまな機能を持つその他のさまざまなタイプのハードウェア アクセラレータが含まれます。

<!-- source: EN PDF p7; unit 15 -->

カーネルドライバー層

<!-- source: EN PDF p7; unit 16 -->

Linux カーネル コーデック ハードウェア ドライバーには、デバイス ドライバーと関連する MMU、メモリ、クロック、電源管理モジュールが含まれています。サポートされているプラ​​ットフォームは主に Linux カーネル バージョン 3.10、4.4、4.19、5.10、および 6.1 です。 MPP ライブラリはカーネル ドライバーに依存します。

<!-- source: EN PDF p7; unit 17 -->

MPP層

<!-- source: EN PDF p7; unit 18 -->

ユーザー空間 MPP レイヤーは、異なるオペレーティング システムと異なるチップ プラットフォーム間の違いを保護し、上位ユーザーに統合された MPI インターフェイスを提供します。 MPP レイヤーには、MPI モジュール、OSAL モジュール、HAL モジュール、ビデオ デコーダ / ビデオ エンコーダ、およびビデオ処理モジュールが含まれます。

<!-- source: EN PDF p7; unit 19 -->

オペレーティングシステム層

<!-- source: EN PDF p7; unit 20 -->

MPP ユーザースペース オペレーティング プラットフォーム、Android や Debian などの Linux ディストリビューション

<!-- source: EN PDF p7; unit 21 -->

アプリケーション層

<!-- source: EN PDF p7; unit 22 -->

MPP層は、OpenMax、ffmpeg、gstreamerなどのMPIによる各種ミドルウェアに適応したり、お客様の上位アプリケーションから直接呼び出したりすることができます。

<!-- source: EN PDF p8; unit 23 -->

### 1.3 サポートされるプラットフォーム {#13-supported-platform}

<!-- source: EN PDF p8; unit 24 -->

#### 1.3.1 ソフトウェアプラットフォーム {#131-software-platform}

<!-- source: EN PDF p8; unit 25 -->

MPP は、さまざまなバージョンの Android プラットフォームおよび純粋な Linux プラットフォームでの実行をサポートします。

<!-- source: EN PDF p8; unit 26 -->

これは、Rockchip3.10、4.4、4.19および5.10 Linuxカーネルをサポートし、vcodec_serviceデバイスドライバと対応するDTS構成を要件としてサポートします。

<!-- source: EN PDF p8; unit 27 -->

#### 1.3.2 ハードウェアプラットフォーム {#132-hardware-platform}

<!-- source: EN PDF p8; unit 28 -->

Rockchip メインストリーム チップ プラットフォームのさまざまなシリーズをサポートします。

<!-- source: EN PDF p8; unit 29 -->

RK3288シリーズ、RK3368シリーズ、RK3399シリーズ、RK3588シリーズ

<!-- source: EN PDF p8; unit 30 -->

RK30xxシリーズ、RK312xシリーズ、RK322xシリーズ、RK332xシリーズ

<!-- source: EN PDF p8; unit 31 -->

RV1109/RV1126シリーズ(注:RV1107/RV1108は、徐々にサポートしません)

<!-- source: EN PDF p8; unit 32 -->

### 1.4 サポートされる機能 {#14-supported-function}

<!-- source: EN PDF p8; unit 33 -->

MPP エンコードおよびデコード機能が異なるチップ プラットフォームで実行されている場合、多くの大きな違いがあります。対応するチップのマルチメディア ベンチマークを参照してください。

<!-- source: EN PDF p8; unit 34 -->

### 1.5 注意事項 {#15-attentions}

<!-- source: EN PDF p8; unit 35 -->

MPP の使用法とデモをすぐに理解したい場合は、第 4 章の MPP デモの説明に進んでください。

<!-- source: EN PDF p8; unit 36 -->

MPPコードを素早くコンパイルして使用したい場合は、MPPライブラリのコンパイルと使用方法をご覧ください。MPP設計と設計原則については、MPPコードルートディレクトリのreadme.txt、ドキュメントディレクトリのtxt文書、ヘッダーファイルの注釈を参照してください。

<!-- source: EN PDF p8; unit 37 -->

## . . インターフェイス設計指示 {#2-interface-design-instruction}

<!-- source: EN PDF p8; unit 38 -->

この章では、MPP を使用する過程でユーザーに直接公開されるデータ構造と、データ構造の使用方法について説明します。

<!-- source: EN PDF p8; unit 39 -->

ビデオのエンコード、デコード、およびビデオ処理プロセスでは、ビットストリーム データ、画像データ、メモリ データなどの大量のデータ インタラクションを処理する必要があり、さらに上位アプリケーションとカーネル ドライバー間の相互関係にも対処する必要があるため、MPP は上位層とのインタラクション用に MPI インターフェイスを設計しました。この章では、MPI インターフェイスで使用されるデータ構造と設計原理について説明します。

<!-- source: EN PDF p9; unit 40 -->

### 2.1 インターフェース構造の概要 {#21-interface-structure-overview}

<!-- source: EN PDF p9; unit 41 -->

次の図は、MPI インターフェイスで使用される主なデータ構造を示しています。

<!-- source: EN PDF p9; unit 42 -->

![オリジナルテクニカルフィギュア、英語PDFページ9](/docs/rockchip-mpp/assets/en-p009-figure-01.webp)

<!-- source: EN PDF p9; unit 43 -->

図2 MPIインターフェースで使用されるデータ構造

<!-- source: EN PDF p9; unit 44 -->

MppMem は、ライブラリ C の malloc メモリのカプセル化です。

<!-- source: EN PDF p9; unit 45 -->

MppBuffer は、ハードウェアの dmabuf メモリをカプセル化したものです。

<!-- source: EN PDF p9; unit 46 -->

MppPacket は 1 次元のバッファ カプセル化であり、MppMem と MapBuffer から生成できます。主にビットストリーム データを表すために使用されます。

<!-- source: EN PDF p9; unit 47 -->

MppFrame は 2 次元フレーム データのカプセル化であり、MppMem と MapBuffer から生成できます。主に画像データを表現するために使用されます。

<!-- source: EN PDF p9; unit 48 -->

MppPacket と MapFrame を使用すると、一般的なビデオのエンコードとデコードを簡単かつ効果的に実行できます。

<!-- source: EN PDF p9; unit 49 -->

たとえば、ビットストリームを入力側でビデオデコードすると、アドレスとサイズをMppPacketに割り当てます。 put_packetインターフェイスを介して入力し、出力側のget_frameインターフェースを介して入力イメージMppFrameを取得します。 最も簡単なビデオデコードプロセスを完了します。

<!-- source: EN PDF p10; unit 50 -->

![オリジナルテクニカルフィギュア、英語PDFページ10](/docs/rockchip-mpp/assets/en-p010-figure-01.webp)

Figure コード/ログのコピー可能な転写 (ソース テキストは保持されます。実行可能であることを主張するものではありません):

```text
Input thread:

Allocate input stream memory;
Initialize MppPacket pkt;

While (!EOF) {
    Read file to pkt;
    Setup pkt valid length;
    Setup pkt EOS flag;

RESEND_PKT:
    ret = decode_put_packet(pkt);
    IF (ret == NOT_OK)
        Wait and goto RESEND_PKT;
}
Deinitialize pkt;
Release input stream memory;

Output thread:

MppFrame frm;

While (!EOS) {
    ret = decode_get_frame(&frm);
    IF (ret == OK && frm != NULL) {
        Write frm to file or display frm;
        Read EOS flag from frm;
        Release frm;
    }
}
```

<!-- source: EN PDF p10; unit 51 -->

図 3 シンプルなインターフェイスを使用してビデオ デコードを実現する

<!-- source: EN PDF p10; unit 52 -->

MppMeta および MPTask は、指定された入出力モードなどの複雑な使用モードをサポートできる入出力タスク用の高度な組み合わせインターフェイスです。時々使用されます。

<!-- source: EN PDF p10; unit 53 -->

注意:上記のインターフェースのデータ構造は、拡張子を容易にし、互換性を転送するために、void*handle を使用して参照されます。この段落で述べたメンバーは、mpp_xxx_set/get_xxx などのインタフェースを介してアクセスされます。

<!-- source: EN PDF p10; unit 54 -->

### 2.2 メモリ構造(MppBuffer) {#22-memory-structuremppbuffer}

<!-- source: EN PDF p10; unit 55 -->

MppBuffer は主にハードウェアのメモリ ブロックを記述するために使用されます。メモリブロックの割り当てと解放、参照カウンタの増減などの機能を提供します。これまでのところ、イオン/DRM アロケータはサポートされています。いくつかの重要なパラメータを以下に示します。

<!-- source: EN PDF p10; unit 56 -->

| パラメータ名 | パラメータの種類 | 説明 |
| --- | --- | --- |
| ptr | 無効 * | メモリブロックの仮想アドレスを表します。 |
| サイズ | size_t | メモリブロックのサイズを表します。 |
| fd | 整数 | メモリ ブロックのユーザー空間ファイル ハンドラーを表します。 |

<!-- source: EN PDF p10; unit 57 -->

デコード処理では、通常、デコードされたピクチャ バッファを固定バッファ プールでリサイクルする必要があります。この動作を実現するために、MPP は MppBuffer に基づいて MppBufferGroup を定義します。使用方法は次の 2 つがあります。

<!-- source: EN PDF p11; unit 58 -->

![オリジナルテクニカルフィギュア、英語PDFページ11](/docs/rockchip-mpp/assets/en-p011-figure-01.webp)

<!-- source: EN PDF p11; unit 59 -->

図 4 MppBuffer の通常の使用法

<!-- source: EN PDF p11; unit 60 -->

プロシージャの擬似コードは次のようになります。

<!-- source: EN PDF p11; unit 61 -->

![オリジナルテクニカルフィギュア、英語PDFページ11](/docs/rockchip-mpp/assets/en-p011-figure-02.webp)

Figure コード/ログのコピー可能な転写 (ソース テキストは保持されます。実行可能であることを主張するものではありません):

```text
MppBuffer normal usage

MppBufferGroup group = NULL;

// Acquire buffer pool and limit buffer size and buffer count
mpp_buffer_group_get_internal(&group, type);
mpp_buffer_group_limit_config(group, size, count);

// Configure buffer pool to decoder, let decoder get buffer from
// buffer pool to decode.
mpi->control(dec, MPP_DEC_SET_EXT_BUF_GROUP, group);

// Start decoding process
while (!end_of_decoding) {
    {   // MPP decoder behave is within brackets.
        // MPP decoder uses buffer data.
        MppBuffer buffer_in_mpp_decoder;
        // Decoder get buffer from buffer pool internally.
        mpp_buffer_get(group, &buffer_in_mpp_decoder);
        // Decode image data to buffer.
        ...
    }
    mpi->decode_get_frame(&frame);
    // Output MppBuffer to external user
    MppBuffer buffer_of_user = mpp_frame_get_buffer(frame);
    // Process to image pixel data
    ......
    // User release reference of MppBuffer and MppFrame
    mpp_buffer_put(buffer_of_user);
    mpp_frame_deinit(frame);
}

// Release buffer pool
mpp_buffer_group_put(group);
```

<!-- source: EN PDF p12; unit 62 -->

この方法では、デコード処理でデコーダのゼロコピー出力を実装できます（デコーダの出力フレームはデコーダで使用される参照フレームと同じです）。しかし、ゼロコピー表示を実現するのは容易ではありません（デコーダの出力フレームをディスプレイ側に直接表示できない場合もあります）。同時に、ユーザーはデコーダのメモリ空間要件を知る必要があります。

<!-- source: EN PDF p12; unit 63 -->

MppBufferGroup を使用するもう 1 つの方法は、外部インポートされたバッファーを管理するためのみのバッファー マネージャーとして使用することです。その使用法は次のように示されます。

<!-- source: EN PDF p12; unit 64 -->

![オリジナルテクニカルフィギュア、英語PDFページ12](/docs/rockchip-mpp/assets/en-p012-figure-01.webp)

<!-- source: EN PDF p12; unit 65 -->

図 5 MppBuffer 外部インポートの使用法

<!-- source: EN PDF p12; unit 66 -->

プロシージャの擬似コードは次のようになります。

<!-- source: EN PDF p13; unit 67 -->

![オリジナルテクニカルフィギュア、英語PDF13ページ](/docs/rockchip-mpp/assets/en-p013-figure-01.webp)

Figure コード/ログのコピー可能な転写 (ソース テキストは保持されます。実行可能であることを主張するものではありません):

```text
MppBuffer usage of import external buffer (Zero-copy display)

MppBufferGroup group = NULL;
MppBufferInfo info[16];

// Acquire the buffer pool.
mpp_buffer_group_get_external(&group, type);

// import extern buffer to the buffer pool
mpp_buffer_commit(group, &info[0]);
mpp_buffer_commit(group, &info[1]);
...
...

// Configure buffer pool to decoder let decoder get buffer to
// decode from buffer pool
mpi->control(dec, MPP_DEC_SET_EXT_BUF_GROUP, group);

// Start decoding procedural.
while (!end_of_decoding) {
    {   // MPP decoder behave is within brackets.
        // MPP decoder uses buffer data.
        MppBuffer buffer_in_mpp_decoder;
        // Decoder get buffer from buffer pool internally.
        mpp_buffer_get(group, &buffer_in_mpp_decoder);
        // Decode image data to buffer.
        ...
    }
    mpi->decode_get_frame(&frame);
    // Output MppBuffer to external user
    MppBuffer buffer_of_user = mpp_frame_get_buffer(frame);
    // Process to image pixel data
    ......
    // User release reference of MppBuffer and MppFrame
    mpp_buffer_put(buffer_of_user);
    mpp_frame_deinit(frame);
}

// Release buffer pool
mpp_buffer_group_put(group);
```

<!-- source: EN PDF p13; unit 68 -->

この手順により、デコーダが外部バッファを使用できるようになり、OpenMax/ffmpeg/gstreamer などのミドルウェアに適応し、ユーザーの上位アプリケーションに適応しやすくなります。ゼロコピー表示も簡単に実現できます。

<!-- source: EN PDF p13; unit 69 -->

### 2.3 ビットストリーム構造(MppPacket) {#23-bitstream-structurempppacket}

<!-- source: EN PDF p13; unit 70 -->

MppPacket は主に、1 次元ビットストリーム データの関連情報、特に有効なデータの位置と長さを記述するために使用されます。 MppPacket のいくつかの重要なパラメータを以下に示します。

<!-- source: EN PDF p14; unit 71 -->

| パラメータ名 | パラメータの種類 | 説明 |
| --- | --- | --- |
| データ | 無効 * | バッファ空間の開始アドレスを表します。 |
| サイズ | size_t | バッファスペースのサイズを表します。 |
| 位置 | 無効 * | バッファ空間内の有効なデータの開始アドレスを表します。 |
| 長尺 長 | size_t | バッファスペースで有効なデータの長を表現します。 decode_put_packet がパケットストリームを呼び出した後に 0 に長さが変更されると、パケットストリームが消費されます。 |

<!-- source: EN PDF p14; unit 72 -->

それらの関係を以下に示します。

<!-- source: EN PDF p14; unit 73 -->

![オリジナルテクニカルフィギュア、英語PDF 14ページ](/docs/rockchip-mpp/assets/en-p014-figure-01.webp)

<!-- source: EN PDF p14; unit 74 -->

図 6 MppPacket の重要なパラメータの説明

<!-- source: EN PDF p14; unit 75 -->

MppPacket のその他の構成パラメータは次のとおりです。

<!-- source: EN PDF p14; unit 76 -->

| パラメータ名 | パラメータの種類 | 説明 |
| --- | --- | --- |
| ポイント | RK_U64 | 表示タイムスタンプ(Present Time Stamp)を表します |
| dts | RK_U64 | デコードタイムスタンプを表します(Decoding Time Stamp) |
| イオス | RK_U32 | ストリームの終了フラグ(End Of Stream)を表します |
| バッファ | Mppバッファ | MppPacketに関連付けられたMppBufferを表します |
| 旗 | RK_U32 | 下記のフラグを含むMPP内で使用されるフラグビットを表現します。 #define MPP_PACKET_FLAG_EOS (0x00000001) #define MPP_PACKET_FLAG_EXTRA_DATA (0x00000002) #define MPP_PACKET_FLAG_INTERNAL (0x00000004) #define MPP_PACKET_FLAG_INTRA (0x00000008) |

<!-- source: EN PDF p14; unit 77 -->

MppPacket は 1 次元メモリを記述する構造体であり、割り当てられたメモリまたは MppBuffer メモリを使用して初期化する必要があります。 MppPacket をリリースするときは、いくつかの状況が考えられます。

<!-- source: EN PDF p14; unit 78 -->

外部 malloc アドレスが MppPacket に設定されている場合、メモリは解放されません。次の例に示すように。

<!-- source: EN PDF p15; unit 79 -->

![オリジナルテクニカルフィギュア、英語PDFページ 15](/docs/rockchip-mpp/assets/en-p015-figure-01.webp)

Figure コード/ログのコピー可能な転写 (ソース テキストは保持されます。実行可能であることを主張するものではありません):

```text
void *data = malloc(size);
MppPacket pkt = NULL;

mpp_packet_init(&pkt, data, size);
mpp_packet_deinit(&pkt); // <<-- NOT release data

free(data);
```

<!-- source: EN PDF p15; unit 80 -->

copy_init で MppPacket が生成されると、コピーが完了すると、コピー中に割り当てられたメモリがリリースされます。次の例のように。

<!-- source: EN PDF p15; unit 81 -->

![オリジナルテクニカルフィギュア、英語PDFページ 15](/docs/rockchip-mpp/assets/en-p015-figure-02.webp)

Figure コード/ログのコピー可能な転写 (ソース テキストは保持されます。実行可能であることを主張するものではありません):

```text
void *data = malloc(size);
MppPacket pkt = NULL;
MppPacket pkt_copy = NULL;

mpp_packet_init(&pkt, data, size);
mpp_packet_copy_init(&pkt_copy, pkt);

mpp_packet_deinit(&pkt); // <<-- NOT release data
mpp_packet_deinit(&pkt_copy); // <<-- release allocated memory

free(data);
```

<!-- source: EN PDF p15; unit 82 -->

MppBufferからMppPacketを生成する場合、MppBufferはMppPacket作成時に参照され、MppPacket解放時に逆参照されます。

<!-- source: EN PDF p15; unit 83 -->

![オリジナルテクニカルフィギュア、英語PDFページ 15](/docs/rockchip-mpp/assets/en-p015-figure-03.webp)

Figure コード/ログのコピー可能な転写 (ソース テキストは保持されます。実行可能であることを主張するものではありません):

```text
MppBuffer buffer;
MppPacket pkt = NULL;

mpp_buffer_get(NULL, &buffer, size);

mpp_packet_init_with_buffer(&pkt, buffer); // <<-- Auto increase reference

mpp_packet_deinit(&pkt); // <<-- Auto decrease reference
mpp_buffer_put(buffer);
```

<!-- source: EN PDF p15; unit 84 -->

### 2.4 画像構造(MppFrame) {#24-image-structuremppframe}

<!-- source: EN PDF p15; unit 85 -->

MppFrame は主に、2 次元画像バッファの関連情報、有効なデータの位置と長さを定義するために使用されます。 MppFrame のいくつかの重要なパラメータを以下に示します。

<!-- source: EN PDF p16; unit 86 -->

| パラメータ名 | パラメータの種類 | 説明 |
| --- | --- | --- |
| 幅 | RK_U32 | ピクセル単位で水平方向のピクセル数を表します。 |
| 高さ | RK_U32 | ピクセル単位で、縦方向のピクセル数を表します。 |
| hor_stride | RK_U32 | 縦方向の2つの隣接した列間の距離を表し、バイト単位で表します。 |
| ver_stride | RK_U32 | 1 の 1 単位で、画像コンポーネント間で間隔をあけている行の数を表します。 |

<!-- source: EN PDF p16; unit 87 -->

![オリジナルテクニカルフィギュア、英語PDFページ 16](/docs/rockchip-mpp/assets/en-p016-figure-01.webp)

<!-- source: EN PDF p16; unit 88 -->

図 7 MppFrame の重要なパラメータの説明

<!-- source: EN PDF p16; unit 89 -->

MppFrame のその他の構成パラメータは以下にリストされています。

<!-- source: EN PDF p17; unit 90 -->

| パラメータ名 | パラメータの種類 | 説明 |
| --- | --- | --- |
| モード | RK_U32 | 画像データ フレーム フィールドのプロパティを表します。 |
| ポイント | RK_U64 | ディスプレイタイムスタンプをイメージ(現時点スタンプ)に表示する |
| dts | RK_U64 | イメージの解読の時間スタンプ(デコード時間スタンプ)を表します |
| イオス | RK_U32 | 画像の末尾のストリームフラグ(ストリーム終了)を表します。 |
| errinfo(エルフ) | RK_U32 | 画像のエラーフラグを、イメージにデコードエラーがあるかどうかを表します。 |
| ディスクガード | RK_U32 | 画像を破棄するマークを表します。 画像デコードの参照関係が要件を満たしていない場合は、フレームイメージは破棄されず表示されないようにマークされます。 |
| buf_size | size_t | 画像の形式やデコードされたデータの形式に関連する、画像が割り当てる必要があるバッファのサイズを表します。 |
| info_change | RK_U32 | 真の場合、現在のMppFrameはビットストリーム情報の変更をマークするための記述的な構造で、幅、高さ、ストライド、または画像フォーマットの変更を示す。 info_changeの理由は1です。 画像シーケンスの幅と高さの変更。 2. . 画像シーケンスフォーマットの変更は、例えば8ビットから10ビットまでです。 info_changeがデコーダーによって使用されるメモリプールを実際に配置する必要があると生成されると。 |

<!-- source: EN PDF p17; unit 91 -->

![オリジナルテクニカルフィギュア、英語PDF 17ページ](/docs/rockchip-mpp/assets/en-p017-figure-01.webp)

Figure コード/ログのコピー可能な転写 (ソース テキストは保持されます。実行可能であることを主張するものではありません):

```text
/*
 * bit definition for mode flag in MppFrame
 */
/* progressive frame */
#define MPP_FRAME_FLAG_FRAME          (0x00000000)
/* top field only */
#define MPP_FRAME_FLAG_TOP_FIELD      (0x00000001)
/* bottom field only */
#define MPP_FRAME_FLAG_BOT_FIELD      (0x00000002)
/* paired field */
#define MPP_FRAME_FLAG_PAIRED_FIELD   (MPP_FRAME_FLAG_TOP_FIELD|MPP_FRAME_FLAG_BOT_FIELD)
/* paired field with field order of top first */
#define MPP_FRAME_FLAG_TOP_FIRST      (0x00000004)
/* paired field with field order of bottom first */
#define MPP_FRAME_FLAG_BOT_FIRST      (0x00000008)
/* paired field with unknown field order (MBAFF) */
#define MPP_FRAME_FLAG_DEINTERLACED    (MPP_FRAME_FLAG_TOP_FIRST|MPP_FRAME_FLAG_BOT_FIRST)
#define MPP_FRAME_FLAG_FIELD_ORDER_MASK (0x0000000C)
// for multi-view stream
#define MPP_FRAME_FLAG_VIEW_ID_MASK   (0x000000f0)
```

<!-- source: EN PDF p18; unit 92 -->

| パラメータ名 | パラメータの種類 | 説明 |
| --- | --- | --- |
| フィードバック | MppFrameFormat(MppFrameFormat)の仕様 | 画像カラースペースフォーマットとメモリアレンジを表します。 |
| color_range | MppFrameColorRangeの特長 | 画像データの色空間範囲を表す: YUVフルレンジ:0〜255(8bit) YUVリミット範囲:16〜235(8bit) |
| バッファ | Mppバッファ | MppFrame に対応する MppBuffer を表します。 |

<!-- source: EN PDF p18; unit 93 -->

![オリジナルテクニカルフィギュア、英語PDFページ 18](/docs/rockchip-mpp/assets/en-p018-figure-01.webp)

Figure コード/ログのコピー可能な転写 (ソース テキストは保持されます。実行可能であることを主張するものではありません):

```text
typedef enum {
    MPP_FMT_YUV420SP       = MPP_FRAME_FMT_YUV,       /* YYYY... UV... (NV12)    */
    /*
     * A rockchip specific pixel format, without gap between pixel against
     * the P010_10LE/P010_10BE
     */
    MPP_FMT_YUV420SP_10BIT,
    MPP_FMT_YUV422SP,                                 /* YYYY... UVUV... (NV24)  */
    MPP_FMT_YUV422SP_10BIT,                            ///< Not part of ABI
    MPP_FMT_YUV420P,                                  /* YYYY... U...V... (I420) */
    MPP_FMT_YUV420SP_VU,                               /* YYYY... VUVUVU... (NV21) */
    MPP_FMT_YUV422P,                                  /* YYYY... UU...VV... (422P) */
    MPP_FMT_YUV422SP_VU,                               /* YYYY... VUVUVU... (NV42) */
    MPP_FMT_YUV422_YUYV,                               /* YUYVYUYV... (YUY2)      */
    MPP_FMT_YUV422_UYVY,                               /* UYVYUYVY... (UYVY)      */
    MPP_FMT_YUV400SP,                                  /* YYYY...                 */
    MPP_FMT_YUV440SP,                                  /* YYYY... UVUV...         */
    MPP_FMT_YUV411SP,                                  /* YYYY... UV...           */
    MPP_FMT_YUV444SP,                                  /* YYYY... UVUVUVUV...     */
    MPP_FMT_YUV_BUTT,
    MPP_FMT_RGB565        = MPP_FRAME_FMT_RGB,         /* 16-bit RGB              */
    MPP_FMT_BGR565,                                    /* 16-bit RGB              */
    MPP_FMT_RGB555,                                    /* 15-bit RGB              */
    MPP_FMT_BGR555,                                    /* 15-bit RGB              */
    MPP_FMT_RGB444,                                    /* 12-bit RGB              */
    MPP_FMT_BGR444,                                    /* 12-bit RGB              */
    MPP_FMT_RGB888,                                    /* 24-bit RGB              */
    MPP_FMT_BGR888,                                    /* 24-bit RGB              */
    MPP_FMT_RGB101010,                                 /* 30-bit RGB              */
    MPP_FMT_BGR101010,                                 /* 30-bit RGB              */
    MPP_FMT_ARGB8888,                                  /* 32-bit RGB              */
    MPP_FMT_ABGR8888,                                  /* 32-bit RGB              */
    MPP_FMT_RGB_BUTT,
    /* similar to I420, but Pixels are grouped in macroblocks of 8x4 size */
    MPP_FMT_YUV420_8Z4    = MPP_FRAME_FMT_COMPLEX,
    /* The end of these formats have a complex layout */
    MPP_FMT_COMPLEX_BUTT,
    MPP_FMT_BUTT         = MPP_FMT_COMPLEX_BUTT,
} ? end MppFrameFormat ? MppFrameFormat;
```

<!-- source: EN PDF p18; unit 94 -->

![オリジナルテクニカルフィギュア、英語PDFページ 18](/docs/rockchip-mpp/assets/en-p018-figure-02.webp)

Figure コード/ログのコピー可能な転写 (ソース テキストは保持されます。実行可能であることを主張するものではありません):

```text
/*
 * MPEG vs JPEG YUV range.
 */
typedef enum {
    MPP_FRAME_RANGE_UNSPECIFIED = 0,
    MPP_FRAME_RANGE_MPEG        = 1,    ///< the normal 219*2^(n-8) "MPEG" YUV ranges
    MPP_FRAME_RANGE_JPEG        = 2,    ///< the normal     2^n-1   "JPEG" YUV ranges
    MPP_FRAME_RANGE_NB,                ///< Not part of ABI
} MppFrameColorRange;
```

<!-- source: EN PDF p18; unit 95 -->

デコーダにとって、MppFrame はその出力情報構造体です。ビットストリームのデコードされた情報 (ピクセル データ、pts、エラー情報、その他の関連情報を含む) は、MppFrame 構造内で呼び出し元に提供される必要があります。 MppFrame の PTS / DTS および EOS フラグは、対応する入力 MppPacket から継承されます。

<!-- source: EN PDF p18; unit 96 -->

一方、入力ストリームの解像度がMppFrameのinfo_changeフラグを変更したら、バッファプールを修正するために必要なユーザーにinfo_changeイベントが通知されます。

<!-- source: EN PDF p18; unit 97 -->

### 2.5 高度なタスク構造 (MppTask) {#25-advanced-task-structure-mpptask}

<!-- source: EN PDF p18; unit 98 -->

MppPacketとMppFrameのインターフェースがユーザーの要件を満たすことができないとき、MppTaskをデータコンテナとして使用して、より複雑な入力と出力要件を満たします。MppTaskは、poll / dequeuer / enqueueインターフェイスと組み合わせて使用する必要があります。put_packet / get_frameなどの簡単なプロセスインターフェイスと比較して、MppTaskは複雑なプロセスと低効率性があり、複雑な要件を満たすコストです。

<!-- source: EN PDF p19; unit 99 -->

![オリジナルテクニカルフィギュア、英語PDFページ 19](/docs/rockchip-mpp/assets/en-p019-figure-01.webp)

<!-- source: EN PDF p19; unit 100 -->

図 8 入出力に MppTask を使用する

<!-- source: EN PDF p19; unit 101 -->

MppTaskは、キーワード値(MppMetaKey)で拡張できる構造で、サポートされているデータタイプを拡張することで複雑な高レベルの要件をサポートしています。MppTaskの異なるキーワードデータは、mpp_task_meta_set/get_xxxシリーズインターフェイスを使用してアクセスすることができます。

<!-- source: EN PDF p19; unit 102 -->

![オリジナルテクニカルフィギュア、英語PDFページ 19](/docs/rockchip-mpp/assets/en-p019-figure-02.webp)

<!-- source: EN PDF p19; unit 103 -->

図 9 MppTask でサポートされるデータ型とキーワード型

<!-- source: EN PDF p19; unit 104 -->

実際の使用では、デキューインターフェイスによって MPP の入力ポートから MppTask を取得する必要があります。 mpp_task_meta_set_xxx シリーズ インターフェイスを介して MppTask にデータを設定し、処理のために MPP インスタンスにエンキューします。 MPP の出力ポートのワークフローも同様です。ただし、MppTask からデータを取得するには、mpp_task_meta_set_xxx のシリアル インターフェイスを mpp_task_meta_get_xxx のシリアル インターフェイスに置き換える必要があります。

<!-- source: EN PDF p19; unit 105 -->

現在、実用的なエンコーダ インターフェイスと MJPEG デコード インターフェイスは MppTask で実装されています。

<!-- source: EN PDF p20; unit 106 -->

### 2.6 インスタンスコンテキスト構造体(MppCtx) {#26-instance-context-structuremppctx}

<!-- source: EN PDF p20; unit 107 -->

MppCtx は、デコーダーやエンコーダとしてユーザーに提供される MPP インスタンスのコンテキスト・ハンドルです。ユーザーは、mpp_create 関数による MppCtx インスタンスと MppApi 構造を作成できます。エンコーディングの種類を初期化したり、mpp_init 関数でデコードしたりフォーマットをデコードしたり、decode_xxx/encode_xx または poll/dequeuer/enqueue 関数でコンテキストにアクセスしたりできます。最後に使用の最後に mpp_destroy 関数によってそれを破壊します。

<!-- source: EN PDF p20; unit 108 -->

![オリジナルテクニカルフィギュア、英語PDFページ 20](/docs/rockchip-mpp/assets/en-p020-figure-01.webp)

<!-- source: EN PDF p20; unit 109 -->

図 10 MppCtx の使用プロセス

<!-- source: EN PDF p20; unit 110 -->

### 2.7 API構造 MppApi(MPI) {#27-api-structure-mppapimpi}

<!-- source: EN PDF p20; unit 111 -->

MppApi 構造は MPP の API をカプセル化します。ユーザーは、MppApi 構造体で提供される関数ポインターを使用してビデオ コーデック関数を実装します。構造を以下に示します。

<!-- source: EN PDF p21; unit 112 -->

| パラメータ名 | パラメータの種類 | 説明 |
| --- | --- | --- |
| サイズ | RK_U32 | MppApi 構造体のサイズ |
| バージョン | RK_U32 | MppApi 構造バージョン |
| デコード | 機能ポインター | MPP_RET (*デコード)(MppCtx ctx、MppPacketパケット、MppFrame *frame)ビデオデコードインターフェイス、入力と出力を同時に使用しました。 ctx:MPPインスタンスコンテキスト。 パケット:入力ビットストリームフレーム:出力イメージのリターン値:0は正常で非ゼロはエラーコードです。 |
| decode_put_packet | 機能ポインター | MPP_RET (*decode_put_packet) (MppCtx ctx、MppPacketパケット) decode_get_frame と組み合わせて使用されるビデオデコード入力インターフェイス。 ctx :MPP インスタンスコンテキスト。 パケット:Input bitstream 戻り値 :0 は正常で、ストリームが MPP によって処理されていることを示します。 ゼロはエラーであり、ストリームは処理されていないため、ストリームは再センシングする必要があります。 |
| decode_get_frame | 機能ポインター | MPP_RET (*decode_get_frame)(MppCtx ctx、MppFrame *frame) ビデオデコード出力インターフェイス、decode_put_packetと組み合わせて使用されます。 ctx :MPPインスタンスコンテキスト。 フレーム:出力イメージリターン値:0は正常で、出力プロセスの獲得が正常であることを示している、フレームポインターの値があるかどうかを判断する必要があります。 ノンゼロはエラーコードです。 |
| エンコーダ | 機能ポインター | MPP_RET (*encode)(MppCtx ctx、MppFrameフレーム、MppPacket *packet) 個別に使用したビデオエンコーディングインターフェイス、入力および出力。 ctx :MPPインスタンスコンテキスト。 フレーム:input イメージパケット:output bitstream 戻り値:0 は正常で、非ゼロはエラーコードです。 |
| encode_put_frame | 機能ポインター | MPP_RET (*encode_put_frame) (MppCtx ctx、MppFrameフレーム) encode_get_packet と組み合わせて使用されるビデオエンコーディング入力インターフェイス。 ctx :MPP インスタンスコンテキスト。 フレーム:input イメージのリターン値 :0 は正常で非ゼロはエラーコードです。 |

<!-- source: EN PDF p22; unit 113 -->

| パラメータ名 | パラメータの種類 | 説明 |
| --- | --- | --- |
| encode_get_packet | 機能ポインター | MPP_RET (*encode_get_packet) (MppCtx ctx、MppPacket *packet) encode_put_frame と組み合わせて使用されるビデオエンコーディング出力インターフェイス。 ctx :MPP インスタンスコンテキスト。 パケット:output bitstream 戻り値 :0 は正常で、非ゼロはエラーコードです。 |
| ポール | 機能ポインター | MPP_RET (*poll) (MppCtx ctx、MppPortTypeのタイプ、MppPollType のタイムアウト) ポートクエリインターフェイスは、ポートがデキューのために利用可能なデータを持っているかどうかを問い合わせるために使用される。 ctx :MPP インスタンスコンテキスト。 タイプ:ポートタイプは入力ポートと出力ポートに分けられます。 timeout パラメータ、-1 はブロッククエリ、0 は非ブロッククエリ、 正の値がタイムアウトのミリ秒です。戻り値 :0 は正常で、データは取得でき、非ゼロはエラーコードです。 |
| ドキュー | 機能ポインター | MPP_RET (*dequeue) (MppCtx ctx、MppPortTypeのタイプ、MppTask *task) ポートの dequeue インターフェイスは、MppTask 構造をポートから解読するために使用されます。 ctx :MPP インスタンスコンテキスト。 タイプ:ポートタイプは入力ポートと出力ポートに分けられます。 タスク :MppTask 戻り値 :0 は正常で、非ゼロはエラーコードです。 |
| インフォメーション | 機能ポインター | MPP_RET (*enqueue)(MppCtx ctx、MppPortTypeのタイプ、MppTask タスク)ポートのエンキューインターフェイスは、MppTask 構造にポートをフィードするために使用されます。 ctx :MPP インスタンスコンテキスト。 タイプ:ポートタイプは入力ポートと出力ポートに分けられます。 タスク :MppTask 戻り値:0 は正常で、非ゼロはエラーコードです。 |
| リセット | 機能ポインター | MPP_RET (*reset) (MppCtx ctx) リセットインターフェイスは、MppCtxの内部状態をリセットし、利用可能な初期化状態に設定するために使用されます。 Note: リセットインターフェイスはブロックされた同期インタフェースです。 ctx :MPPインスタンスコンテキスト。 戻り値 :0 は正常で、非ゼロはエラーコードです。 |

<!-- source: EN PDF p23; unit 114 -->

| パラメータ名 | パラメータの種類 | 説明 |
| --- | --- | --- |
| コントロール | 機能ポインター | MPP_RET (*control)(MppCtx ctx、MpiCmd cmd、MppParam param) コントロールインターフェイス、MPP インスタンスへの追加の制御操作のためのインタフェース。 ctx :MPP インスタンスコンテキスト。 cmd :Mpi コマンド ID は、異なる種類の制御コマンドを表しています。 param :Mpi コマンドパラメーターは、制御コマンドの追加パラメータを表します。 戻り値 :0 は正常で、非ゼロはエラーコードです。 |

<!-- source: EN PDF p23; unit 115 -->

## 3\. . MPI インターフェイスの指示 {#3-mpi-interface-instructions}

<!-- source: EN PDF p23; unit 116 -->

この章では、ユーザーが MPI インターフェイスを使用するための具体的なプロセスと使用上の考慮事項について説明します。 MPI (Media Process Interface) は、MPP がユーザーに提供するインターフェイスです。これは、ハードウェアのエンコード機能とデコード機能、およびいくつかの必要な関連機能を提供します。 MPI は、C 構造体の関数ポインタを通じてユーザーに提供されます。ユーザーは、MPP コンテキスト構造体 MppCtx と MPI インターフェイス構造体 MppApi を使用して、デコーダおよびエンコーダ機能を実装できます。

<!-- source: EN PDF p23; unit 117 -->

![オリジナルテクニカルフィギュア、英語PDFページ 23](/docs/rockchip-mpp/assets/en-p023-figure-01.webp)

<!-- source: EN PDF p23; unit 118 -->

図 11 MPI インターフェイスの範囲範囲

<!-- source: EN PDF p24; unit 119 -->

上の図に示すように、mpp_create、mpp_init、mpp_destroy は MppCtx を動作させるインターフェースです。 mpp_create インターフェイスは、MPI インターフェイス構造体 MppApi も取得します。実際のエンコードとデコードの処理は、MppApi 構造体の関数ポインタ、つまり上図の赤枠の部分を呼び出すことで実現されます。赤いボックス内の関数呼び出しは、コーデック プロセス インターフェイス put/get_packet/frame と、関連する制御インターフェイスとリセット インターフェイスに分かれています。コーデック インターフェイスの説明を以下に示し、その後、コーデックの動作における重要なポイントをいくつか説明します。

<!-- source: EN PDF p24; unit 120 -->

### 3.1 デコーダのデータ フロー インターフェイス {#31-decoder-data-flow-interface}

<!-- source: EN PDF p24; unit 121 -->

デコダーインターフェイスは入力ストリームと出力イメージの機能をユーザーに提供します。インターフェイス機能は、MppApi構造のdecode_put_packet関数、decode_get_frame関数およびデコード機能です。この機能セットは、最もシンプルなデコードサポートを提供します。

<!-- source: EN PDF p24; unit 122 -->

#### 3.1.1 decode_put_packet {#311-decode_put_packet}

<!-- source: EN PDF p24; unit 123 -->

| Interface definition | MPP_RET decode_put_packet (MppCtx、MppPacketパケット) |
| --- | --- |
| Input parameter | ctx:MPP Decoderインスタンス、packet:入力するビットストリームデータ |
| 戻りパラメータ | 実行時エラーコード |
| 機能 | ストリーム データ パケットを MPP デコーダ インスタンス ctx に入力します。 |

<!-- source: EN PDF p24; unit 124 -->

##### 3.1.1.1 The Form of Input Bit Stream {#3111-the-form-of-input-bit-stream}

<!-- source: EN PDF p24; unit 125 -->

MPPの入力は、カプセル化された情報なしで生中継です。 生のストリーム入力の2つのフォームがあります。

<!-- source: EN PDF p24; unit 126 -->

1 円 全フレームデータ

<!-- source: EN PDF p24; unit 127 -->

入力データはフレームによって分割されています。つまり、MppPacketのデータ入力の各パケットがdecode_put_packet関数に既に1つしか1つの完全なフレームしか含まれていません。この場合、MPPはMPPのデフォルト操作であるパッケージによってストリームを直接処理できます。

<!-- source: EN PDF p24; unit 128 -->

. . 壊れたフレームのデータ

<!-- source: EN PDF p24; unit 129 -->

入力データは長さによってセグメント化され、MppPacketデータのパッケージが1つの完全なフレームだけであるか否かは判断できません。MPPは内部でフレームのセグメンテーション操作を必要とします。MPPは、この壊れたフレームデータもサポートできます。しかし、mpp_initの前に、MPP_DEC_SET_PARSER_SPLIT_MODEコマンドを介してneed_splitフラグを設定する必要があります。

<!-- source: EN PDF p24; unit 130 -->

![オリジナルテクニカルフィギュア、英語PDF24ページ](/docs/rockchip-mpp/assets/en-p024-figure-01.webp)

Figure コード/ログのコピー可能な転写 (ソース テキストは保持されます。実行可能であることを主張するものではありません):

```text
// NOTE: decoder split mode need to be set before init
RK_U32 need_split = 1;
mpi_cmd = MPP_DEC_SET_PARSER_SPLIT_MODE;
param = &need_split;
ret = mpi->control(ctx, mpi_cmd, param);
if (MPP_OK != ret) {
    mpp_err("mpi->control failed\n");
    goto MPP_TEST_OUT;
}
```

<!-- source: EN PDF p25; unit 131 -->

このように、decode_put_packet で入力したフレームデータが MPP 内のフレームで分割され、フレーム全体のデータと同じ方法で処理されます。

<!-- source: EN PDF p25; unit 132 -->

これら 2 つの状況が混在すると、ビットストリーム デコード エラーが発生します。

<!-- source: EN PDF p25; unit 133 -->

フレーム全体のデータ処理はより効率的ですが、入力前に解析してフレームをセグメント化する必要があります。壊れたフレーム データの処理は簡単に使用できますが、効率は影響を受けます。

<!-- source: EN PDF p25; unit 134 -->

mpi_dec_testテストケースでは、デフォルトモードが壊れたフレームモードです。 RockchipAndroid SDKでは、フレームモード全体が使用されます。 ユーザーは、アプリケーションシナリオやプラットフォーム条件に応じて選ぶことができます。

<!-- source: EN PDF p25; unit 135 -->

##### 3.1.1.2 入力ビットストリームの消費 {#3112-consumption-of-input-bit-stream}

<!-- source: EN PDF p25; unit 136 -->

入力MppPacketの有効なデータ長は「length」です。 decode_put_packet を入力した後、入力ストリームが正常に消費された場合、関数の戻り値は 0 (MPP_OK) になり、MppPacket の長さは 0 にクリアされます。入力ストリームが処理されていない場合は、ゼロ以外のエラー コードが返され、MppPacket の長さは変更されません。

<!-- source: EN PDF p25; unit 137 -->

##### 3.1.1.3 関数呼び出しの動作モード {#3113-working-mode-of-function-call}

<!-- source: EN PDF p25; unit 138 -->

decode_put_packet 関数は、生ビットストリームを MPP インスタンスに入力することですが、MPP インスタンスがより多くのデータを受信できないことがあります。この時点で、decode_put_packet は非ブロックモードで動作し、エラーコードを直接返します。ユーザーは、返されたエラーコードを取得し、特定の時間待ち、余分なオーバーヘッドを避けるためにストリームデータを再送します。

<!-- source: EN PDF p25; unit 139 -->

##### 3.1.1.4 最大バッファリングパケット数 {#3114-the-number-of-maximum-buffered-packets}

<!-- source: EN PDF p25; unit 140 -->

デフォルトでは、MPP インスタンスは処理キューで 4 つの入力ストリーム パケットを受信できます。入力ストリームの送信が速すぎる場合、エラー コードが報告され、ユーザーは少し待ってからストリームを再送信する必要があります。

<!-- source: EN PDF p25; unit 141 -->

#### 3.1.2 decode_get_frame {#312-decode_get_frame}

<!-- source: EN PDF p25; unit 142 -->

| Interface definition | MPP_RET decode_get_frame (MppCtx、MppFrame *frame) の |
| --- | --- |
| Input parameter | ctx :MPP デコーダインスタンスフレーム :MppFrameインスタンスを取得するポインタ。 |
| 戻りパラメータ | 実行時エラーコード |
| 機能 | MPPデコーダーインスタンスctxからデコードされたフレームのフレームの説明情報を取得します。 |

<!-- source: EN PDF p25; unit 143 -->

MPPでデコードされた画像はMppFrameという構造体で記述されます。また、MppFrame の構造は、MPP デコーダ インスタンスが情報を出力するためのチャネルです。画像のエラー情報や情報変更もMppFrame構造体で出力されます。

<!-- source: EN PDF p26; unit 144 -->

Error information of output image

<!-- source: EN PDF p26; unit 145 -->

エラー情報はerrinfoで、このイメージを解読する過程にエラーがないかを示します。errInfoがゼロでないと、対応するビットストリームを解読する際にエラーが発生したことを意味します。画像にはエラーが破棄されることがあります。

<!-- source: EN PDF p26; unit 146 -->

Space requirement on decoding image

<!-- source: EN PDF p26; unit 147 -->

画像を解読するとき、デコーダーは出力イメージのピクセルデータのためのメモリを得るために必要です。ユーザーは、デコーダーに適切なサイズのバッファを提供する必要があります。スペースサイズ要件は、異なるチッププラットフォームと異なるビデオフォーマットに応じてMPPデコーダで計算されます。計算されたメモリ容量の要件は、MppFrameのメンバー変数buf_sizeを介してユーザーに提供されます。ユーザーは、デコーダーの要件を満たすbuf_size値に応じてメモリを割り当てる必要があります。

<!-- source: EN PDF p26; unit 148 -->

Change of output image information (Info change)

<!-- source: EN PDF p26; unit 149 -->

ビットストリームの幅、高さ、フォーマット、ピクセルビット深度などの情報が変更されると、デコーダはユーザーに報告します。ユーザーは、デコーダに新しいメモリ バッファを更新して、デコーダが使用するメモリ プールを更新する必要があります。これには、メモリ割り当てと使用手順のデコードが含まれます。これについては、「3..2 画像メモリ割り当てとインタラクティブ モード」で説明します。

<!-- source: EN PDF p26; unit 150 -->

#### 3.1.3 decode {#313-decode}

<!-- source: EN PDF p26; unit 151 -->

解読機能は、decode_put_packetとdecode_get_frameデータの組み合わせで、2つの機能のコンポジットコールをユーザーに提供します。 その内部ロジックは次のとおりです。

<!-- source: EN PDF p26; unit 152 -->

1 円 出力イメージを身につけよう

<!-- source: EN PDF p26; unit 153 -->

2\。出力画像が正常に取得された場合、関数は戻ります。

<!-- source: EN PDF p26; unit 154 -->

3\。ビットストリームが正常に送信された場合、関数は戻ります。

<!-- source: EN PDF p26; unit 155 -->

4 円 入力ビットストリームを送信します。

<!-- source: EN PDF p26; unit 156 -->

5\。ビットストリームが正常に送信されたかどうかを確認し、ステップ 1 に戻ります。

<!-- source: EN PDF p26; unit 157 -->

ユーザービューでは、デコード関数はまずデコードされた画像の取得を試みます。デコード画像が得られた場合には、デコード画像を優先的に呼び出し元に返す。デコードされたイメージが出力できない場合は、ビットストリームが送信され、デコードされたイメージの取得を再試行して終了します。

<!-- source: EN PDF p26; unit 158 -->

### 3.2 Decoder control interface {#32-decoder-control-interface}

<!-- source: EN PDF p26; unit 159 -->

#### 3.2.1 control {#321-control}

<!-- source: EN PDF p26; unit 160 -->

rk_mpi_cmd.h で定義されている MpiCmd 列挙型は、制御インターフェイス コマンド ワードを定義します。デコーダおよびデコード プロセス コマンドは次のとおりです。

<!-- source: EN PDF p27; unit 161 -->

![オリジナルテクニカルフィギュア、英語PDFページ27](/docs/rockchip-mpp/assets/en-p027-figure-01.webp)

Figure コード/ログのコピー可能な転写 (ソース テキストは保持されます。実行可能であることを主張するものではありません):

```text
MPP_DEC_CMD_BASE                 = CMD_MODULE_CODEC | CMD_CTX_ID_DEC,
MPP_DEC_SET_FRAME_INFO,          /* vpu api legacy control for buffer slot dimension init */
MPP_DEC_SET_EXT_BUF_GROUP,       /* IMPORTANT: set external buffer group to mpp decoder */
MPP_DEC_SET_INFO_CHANGE_READY,
MPP_DEC_SET_PRESENT_TIME_ORDER,  /* use input time order for output */
MPP_DEC_SET_PARSER_SPLIT_MODE,   /* Need to setup before init */
MPP_DEC_SET_PARSER_FAST_MODE,    /* Need to setup before init */
MPP_DEC_GET_STREAM_COUNT,
MPP_DEC_GET_VPUMEM_USED_COUNT,
MPP_DEC_SET_VC1_EXTRA_DATA,
MPP_DEC_SET_OUTPUT_FORMAT,
MPP_DEC_SET_DISABLE_ERROR,       /* When set it will disable sw/hw error (H.264 / H.265) */
MPP_DEC_SET_IMMEDIATE_OUT,
MPP_DEC_CMD_END,
```

<!-- source: EN PDF p27; unit 162 -->

MPP_DEC_SET_FRAME_INFO

<!-- source: EN PDF p27; unit 163 -->

コマンドパラメータは、デコーダのデフォルト幅と高さ情報を設定するために使用されます。 返されたMppFrame構造は、デコーダから割り当てられる画像バッファサイズを引き出す。 このコマンドは通常、mpp_init以降とdecode_put_packetの前に呼び出されます。

<!-- source: EN PDF p27; unit 164 -->

MPP_DEC_SET_EXT_BUF_GROUP

<!-- source: EN PDF p27; unit 165 -->

コマンド パラメータは MppBufferGroup で、MppBufferGroup をデコーダへのバッファ プールとして設定するために使用されます。このコマンドは画像メモリ割り当てモードに応じて呼び出される位置が異なります。

<!-- source: EN PDF p27; unit 166 -->

MPP_DEC_SET_INFO_CHANGE_READY

<!-- source: EN PDF p27; unit 167 -->

このコマンドにはコマンド パラメータはありません。これは、デコーダの MppBufferGroup が情報変更操作のリセット処理を完了したことをマークするために使用され、デコーダはデコードを続行できます。このコマンドは画像メモリ割り当てモードに応じて呼び出される位置が異なります。

<!-- source: EN PDF p27; unit 168 -->

MPP_DEC_SET_PRESENT_TIME_ORDER

<!-- source: EN PDF p27; unit 169 -->

コマンドパラメータは、特殊なビットストリームタイムスタンプケースを処理するために使用されるRK_U32*です。

<!-- source: EN PDF p27; unit 170 -->

MPP_DEC_SET_PARSER_SPLIT_MODE

<!-- source: EN PDF p27; unit 171 -->

コマンドパラメータは、MPPのプロトコルパーサを有効にするために使用されるRK_U32*で内部フレームセグメンテーションを処理します。デフォルトのビットストリーム入力モードはフレームモード全体であり、入力はフレームセグメント化されます。このコマンドはmpp_initの前に呼び出されます。

<!-- source: EN PDF p27; unit 172 -->

MPP_DEC_SET_PARSER_FAST_MODE

<!-- source: EN PDF p27; unit 173 -->

コマンドパラメータは、MPPで高速フレーム解析を有効にし、デコーダーハードウェアとソフトウェアの並列性を向上させるために使用されるRK_U32*です。ただし、副作用はエラーストリームフラグに影響するので、デフォルトでは無効になっています。このコマンドはmpp_initの前に呼び出されます。

<!-- source: EN PDF p27; unit 174 -->

MPP_DEC_GET_STREAM_COUT

<!-- source: EN PDF p27; unit 175 -->

コマンドパラメータは、RK_U32*です。処理されていないビットストリームパケットの数を取得するには、外部アプリケーションで呼び出されます。それは歴史的なレガシーインターフェイスです。

<!-- source: EN PDF p27; unit 176 -->

MPP_DEC_GET_VPUMEM_USED_COUT

<!-- source: EN PDF p27; unit 177 -->

コマンドパラメータは、RK_U32*です。MPPで使用しているMppBufferの数を取得する外部アプリケーションによって呼び出されます。それは歴史的なレガシーインターフェイスです。

<!-- source: EN PDF p27; unit 178 -->

MPP_DEC_SET_VC1_EXTRA_DATA

<!-- source: EN PDF p27; unit 179 -->

まだ実装されていません。これは歴史的なレガシーインターフェイスです。

<!-- source: EN PDF p27; unit 180 -->

MPP_DEC_SET_OUTPUT_FORMAT

<!-- source: EN PDF p28; unit 181 -->

コマンドパラメータはMppFrameFormatです。 JPEG デコーダの出力画像形式を設定するために、外部アプリケーションによって呼び出されます。デフォルトでは使用されません。

<!-- source: EN PDF p28; unit 182 -->

MPP_DEC_SET_DISABLE_ERROR

<!-- source: EN PDF p28; unit 183 -->

コマンドパラメータは、RK_U32*です。MPPデコーダーのエラー処理を無効にするために使われます。有効にすると、MPPデコードはストリームのエラーフラグを無視し、すべてのデコーダブル画像を出力し、出力MppFrame構造のerrinfoをマークしません。このコマンドはdecode_put_packetの前に呼び出されます。

<!-- source: EN PDF p28; unit 184 -->

MPP_DEC_SET_IMMEDIATE_OUT

<!-- source: EN PDF p28; unit 185 -->

コマンドパラメータは、RK_U32*です。 これは、H.264デコーダーの即時出力モードを有効にするために使用されます。 H.264デコーダが有効になったら、フレームのドロップや画像注文数によって引き起こされるフレームのシーケンスの不連続を無視し、ただ、現在のデコードされたイメージを即座に出力します。 このコマンドは、decode_put_packetの前に呼び出されます。

<!-- source: EN PDF p28; unit 186 -->

MPP_DEC_SET_ENABLE_FAST_PLAY

<!-- source: EN PDF p28; unit 187 -->

コマンドパラメータは、FastPlayMode*です。フレームを出力するためにdpbをフル待ちながら、H.264の高速再生を有効にするために使われます。Iフレームが後にデコードされ、Iフレームの前に表示されている場合は、フレームロスが発生する可能性があります。コマンドはdecode_put_packetの前に呼び出されます。

<!-- source: EN PDF p28; unit 188 -->

#### 3.2.2 リセット {#322-reset}

<!-- source: EN PDF p28; unit 189 -->

リセット インターフェイスは、デコーダを通常の初期化後の状態に復元するために使用されます。

<!-- source: EN PDF p28; unit 190 -->

ユーザーが MppPacket コード ストリームの最後のパケットを送信し、EOS マークをデコーダに入力すると、デコーダはデータの最後のパケットを処理した後に EOS 状態に入り、コード ストリームの受信と処理を行わなくなります。リセット後にのみ、新しいコード ストリームを受信し続けることができます。

<!-- source: EN PDF p28; unit 191 -->

### 3.3 デコーダ使用上のポイント {#33-key-points-on-decoder-usage}

<!-- source: EN PDF p28; unit 192 -->

デコーダを使用するプロセスでは、いくつかの重要な点に注意する必要があります。

<!-- source: EN PDF p28; unit 193 -->

#### 3.3.1 デコーダのシングル/マルチスレッドの使用法 {#331-decoder-singlemultithread-usage}

<!-- source: EN PDF p28; unit 194 -->

MPPデコーダーのMPIインターフェイスはスレッドセーフで、マルチスレッド環境で使用できます。単一スレッドモードはmpi_dec_testデモで表示され、マルチスレッドモードはmpi_dec_mt_testデモに表示されます。

<!-- source: EN PDF p29; unit 195 -->

![オリジナルテクニカルフィギュア、英語PDFページ 29](/docs/rockchip-mpp/assets/en-p029-figure-01.webp)

<!-- source: EN PDF p29; unit 196 -->

![オリジナルテクニカルフィギュア、英語PDFページ 29](/docs/rockchip-mpp/assets/en-p029-figure-02.webp)

<!-- source: EN PDF p29; unit 197 -->

図 12 デコーダのシングル/マルチスレッドの使用法

<!-- source: EN PDF p29; unit 198 -->

#### 3.3.2 画像メモリの割り当てとユーザー対話モード {#332-image-memory-allocation-and-user-interaction-mode}

<!-- source: EN PDF p29; unit 199 -->

デコーダが画像をデコードするときは、ピクセル データを書き込むためのメモリ領域を取得する必要があります。デコードが完了すると、メモリ空間をユーザーに引き渡し、ユーザーが使用を完了した後にデコーダに解放する必要があります。そして、デコーダが閉じられると、すべてのメモリ空間が解放されます。この手順モードでは、デコーダとユーザーの間でゼロコピーの対話を実現できます。 MPP デコーダは、3 つのメモリ割り当てとユーザー インタラクション モードをサポートします。

<!-- source: EN PDF p29; unit 200 -->

##### 3.3.2.1 モード 1: 純粋な内部割り当てモード {#3321-mode-1-pure-internal-allocation-mode}

<!-- source: EN PDF p29; unit 201 -->

画像メモリは MPP デコーダから直接割り当てられます。ユーザーはデコーダ出力イメージを取得し、使用後すぐに解放します。

<!-- source: EN PDF p30; unit 202 -->

![オリジナルテクニカルフィギュア、英語PDFページ 30](/docs/rockchip-mpp/assets/en-p030-figure-01.webp)

<!-- source: EN PDF p30; unit 203 -->

図 13 純粋な内部割り当てモードの概略図

<!-- source: EN PDF p30; unit 204 -->

このようにして、デコーダ制御インターフェースのMPP_DEC_SET_EXT_BUF_GROUPコマンドを呼び出す必要はありません。また、MPP_DEC_SET_INFO_CHANGE_READYコマンドを直接呼び出しるだけです。

<!-- source: EN PDF p30; unit 205 -->

デコーダが情報の変更を報告するときの制御インターフェイス。デコーダは内部でメモリを自動的に割り当てます。ユーザーは取得した各フレームのデータをダイレクト I で解放する必要があります。

<!-- source: EN PDF p30; unit 206 -->

![オリジナルテクニカルフィギュア、英語PDFページ 30](/docs/rockchip-mpp/assets/en-p030-figure-02.webp)

<!-- source: EN PDF p30; unit 207 -->

図 14 デコーダ画像メモリ純粋内部割り当てモードのコード フロー

<!-- source: EN PDF p30; unit 208 -->

利点:

<!-- source: EN PDF p30; unit 209 -->

手順は簡単です。 デモはデコーダのパフォーマンスを評価するためにすぐにセットアップすることができます。 不利な点:

<!-- source: EN PDF p30; unit 210 -->

1\。メモリはデコーダから内部的に割り当てられます。デコーダが破壊されたときにメモリが解放されていない場合、メモリ リークまたはクラッシュが発生する可能性があります。

<!-- source: EN PDF p30; unit 211 -->

2\。デコーダのメモリ使用量を制御できません。デコーダはメモリを制限なく使用できます。ビットストリームがすぐに入力され、ユーザーがデコードされたイメージ メモリを時間内に解放しない場合、デコーダは利用可能なメモリをすぐにすべて消費してしまいます。

<!-- source: EN PDF p30; unit 212 -->

3\。メモリが内部デコーダから割り当てられ、ユーザーの表示システムに互換性がない可能性があるため、ゼロコピー表示を実現することは困難です。

<!-- source: EN PDF p30; unit 213 -->

##### 3.3.2.2 モード 2: 半内部割り当てモード {#3322-mode-2-semi-internal-allocation-mode}

<!-- source: EN PDF p30; unit 214 -->

このモードは、mpi_dec_test デモで使われるデフォルトモードです。ユーザーは、get_frame が返した MppFrame の buf_size に従って MppBufferGroup を作成する必要があります。このモードは、制御インタフェースの MPP_DEC_SET_EXT_BUF_GROUP を通してデコーダーに構成します。ユーザーは、mpp_buffer_group_limit_config インターフェイスを介してデコーダーのメモリ使用を制限することができます。

<!-- source: EN PDF p31; unit 215 -->

![オリジナルテクニカルフィギュア、英語PDFページ 31](/docs/rockchip-mpp/assets/en-p031-figure-01.webp)

<!-- source: EN PDF p31; unit 216 -->

図 15 半内部割り当てモード デコーダのワークフロー

<!-- source: EN PDF p31; unit 217 -->

利点:

<!-- source: EN PDF p31; unit 218 -->

手順は、シンプルでアプローチ可能なので、メモリ使用に制限をかけることができます。 不利な点:

<!-- source: EN PDF p31; unit 219 -->

1\。メモリ空間の制限は正確ではありません。メモリの使用量は100%に固定されず、変動します。

<!-- source: EN PDF p31; unit 220 -->

. . コピーゼロ表示の達成も困難

<!-- source: EN PDF p31; unit 221 -->

##### 3.3.2.3 モード 3: 純粋な外部割り当てモード {#3323-mode-3-pure-external-allocation-mode}

<!-- source: EN PDF p31; unit 222 -->

このモードでは、デコーダは空の外部モード MppBufferGroup を作成することで、外部アロケータ (通常は dmabuf/ion/drm) のメモリ ファイル ハンドルをユーザーからインポートします。 Android プラットフォームでは、Mediaserver は gralloc を通じて SurfaceFlinger からディスプレイ メモリを取得し、gralloc によって取得されたファイル ハンドルを MppBufferGroup にコミットし、制御インターフェイス MPP_DEC_SET_EXT_BUF_GROUP コマンドを通じて MppBufferGroup をデコーダに設定します。その後、MPP デコーダは gralloc によって取得されたメモリ領域をリサイクルします。

<!-- source: EN PDF p31; unit 223 -->

![オリジナルテクニカルフィギュア、英語PDFページ 31](/docs/rockchip-mpp/assets/en-p031-figure-02.webp)

<!-- source: EN PDF p31; unit 224 -->

図 16 純粋外部割り当てモードの概略図

<!-- source: EN PDF p32; unit 225 -->

![オリジナルテクニカルフィギュア、英語PDFページ 32](/docs/rockchip-mpp/assets/en-p032-figure-01.webp)

<!-- source: EN PDF p32; unit 226 -->

図 17 純粋な外部割り当てモード デコーダのワークフロー

<!-- source: EN PDF p32; unit 227 -->

利点:

<!-- source: EN PDF p32; unit 228 -->

外部表示から直接メモリを使用してゼロコピーを簡単に実現できます。 不利な点:

<!-- source: EN PDF p32; unit 229 -->

1\。理解するのも使用するのも難しいです。

<!-- source: EN PDF p32; unit 230 -->

2\。ユーザプログラムの修正が必要です。一部のユーザー プログラムのワークフローでは、純粋な外部割り当てモードの使用が制限されます。

<!-- source: EN PDF p32; unit 231 -->

純粋な外部配信モードの使用に関する注意:

<!-- source: EN PDF p32; unit 232 -->

1\。デコーダが作成される前に画像メモリ プールが作成される場合は、画像メモリのサイズを取得する追加の方法が必要です。

<!-- source: EN PDF p32; unit 233 -->

一般的なYUV420画像メモリ空間計算方法:画像ピクセルデータhor_stride * ver_stride * 3 / 2追加情報:hor_stride * ver_stride / 2

<!-- source: EN PDF p32; unit 234 -->

2\。メモリ ブロックの数は、デコードと表示の両方の要件を考慮する必要があります。メモリ ブロックの数が十分な場合、デコーダがスタックする可能性があります。

<!-- source: EN PDF p32; unit 235 -->

より多くの参照フレームを使用する H.264/H.265 プロトコルでは、デコードを保証するために 20 以上のメモリ ブロックが必要です。他のプロトコルでは、デコードを確実に行うために 10 以上のメモリ ブロックが必要です。

<!-- source: EN PDF p32; unit 236 -->

3\。ビットストリームのデコード プロセス中に情報の変更が発生した場合は、既存の MppBufferGroup をリセットする必要があります。新しい画像メモリ バッファをコミットする必要があり、それに応じて外部ディスプレイを調整する必要があります。

<!-- source: EN PDF p33; unit 237 -->

### 3.4 Encoder data flow interface {#34-encoder-data-flow-interface}

<!-- source: EN PDF p33; unit 238 -->

エンコーダインターフェイスは、画像入力機能とビットストリーム出力機能でユーザーを提供します。インターフェイス機能は、encode_put_frame関数、encode_get_packet関数、MppApi構造のエンコード機能です。この一連の機能は、シンプルなコーディングサポートを提供し、コントロールインターフェイスはエンコーダーを構成する機能を提供します。

<!-- source: EN PDF p33; unit 239 -->

#### 3.4.1 encode_put_frame {#341-encode_put_frame}

<!-- source: EN PDF p33; unit 240 -->

| Interface definition | MPP_RET encode_put_frame (MppCtx、MppFrameフレーム) |
| --- | --- |
| Input parameter | ctx:MPP のデコーダーのインスタンス、フレーム:入力されるイメージ データ |
| 戻りパラメータ | 実行中のエラーコード |
| 機能 | ctxで指定されたMPPエンコーダインスタンスにフレーム画像データを入力します。 |

<!-- source: EN PDF p33; unit 241 -->

##### 3.4.1.1 Function working mode {#3411-function-working-mode}

<!-- source: EN PDF p33; unit 242 -->

エンコーダの入力イメージが通常のケースでは非常に大きいので、画像コピーが実行されている場合は、効率は非常に削減されます。したがって、エンコーダの入力機能は、入力イメージメモリの使用を完了するためにエンコーダハードウェアを待つ必要があります。使用した画像は、呼び出し者に返されます。上記の考慮に基づいて、encode_put_frameは、入力イメージの使用が完了するまで呼び出しをブロックするブロック機能です。特定のソフトウェアには、並行して動作し、動作が低下することができません。

<!-- source: EN PDF p33; unit 243 -->

##### 3.4.1.2 Copy and zero copy input {#3412-copy-and-zero-copy-input}

<!-- source: EN PDF p33; unit 244 -->

エンコーダーの入力は、CPU によって割り当てられたスペースをサポートしていません。 CPU によって割り当てられたアドレスをサポートする必要がある場合は、MppBuffer を割り当て、そこにデータをコピーする必要があります。 This will greatly affect the efficiency.エンコーダは、入力メモリが dmabuf/ion/drm の形式であることを好みます。これにより、最小限のオーバーヘッドでゼロコピー エンコードが可能になります。

<!-- source: EN PDF p34; unit 245 -->

#### 3.4.2 encode_get_packet {#342-encode_get_packet}

<!-- source: EN PDF p34; unit 246 -->

| Interface definition | MPP_RET encode_get_packet (MppCtx、MppPacket *packet) の |
| --- | --- |
| Input parameter | ctx:MPP デコーダーインスタンス、packet:MppPacket のインスタンスを取得するポインタ。 |
| 戻りパラメータ | ランタイムエラーモード |
| 機能 | 完了したエンコーディングのパケット記述情報は、ctx で指定された MPP エンコーダインスタンスから取得されます。 |

<!-- source: EN PDF p34; unit 247 -->

##### 3.4.2.1 Header information and image data {#3421-header-information-and-image-data}

<!-- source: EN PDF p34; unit 248 -->

H.264エンコーダを例にとり、エンコーダの出力データを2つの部分に分けます。ヘッダ情報ビットストリーム(sps/pps)と画像データビットストリーム(I/Pスライス)。 ヘッダー情報は、制御インタフェースのMPP_ENC_GET_EXTRA_INFOコマンドで取得し、encode_get_packetインターフェースを介して画像データを取得する必要があります。 ヘッダー情報取得のタイミングは、制御インタフェースのSET_RC_CFG/SET_PREP_CFG/SET_CODEC_CFGパラメータ設定コマンドが完了します。 パラメータ設定コマンドが呼び出されると、エンコーダは各パラメータを更新します。 更新完了後、最新のヘッダー情報は呼び出して取得できます。

<!-- source: EN PDF p34; unit 249 -->

MPP_ENC_GET_EXTRA_INFO

<!-- source: EN PDF p34; unit 250 -->

##### 3.4.2.2 H.264 encoder output stream format {#3422-h264-encoder-output-stream-format}

<!-- source: EN PDF p34; unit 251 -->

現時点では、ハードウェアの出力ストリームを00 00 00 01のスタートコードで固定するので、encode_get_packet関数は00 00 00 01のスタートコードでコードストリームを取得します。 開始コードを削除する必要がある場合は、開始コードの後にアドレスからコピーすることができます。

<!-- source: EN PDF p34; unit 252 -->

##### 3.4.2.3 Zero copy of code stream data {#3423-zero-copy-of-code-stream-data}

<!-- source: EN PDF p34; unit 253 -->

encode_put_frame と encode_get_packet インターフェイスを使用するときに出力バッファを設定する方法はないので、encode_get_packet を使用したときにコピーが行われます。一般的に、エンコーダの出力ストリームは入力イメージに比べると大きくないため、ビットストリームデータのコピーは許容されます。ゼロコピーインターフェイスを使用する場合は、enqueue/dequeue インターフェイスと MppTask 構造を使用する必要があります。

<!-- source: EN PDF p34; unit 254 -->

#### 3.4.3 エンコード {#343-encode}

<!-- source: EN PDF p34; unit 255 -->

まだ実装されていません

<!-- source: EN PDF p35; unit 256 -->

### 3.5 Encoder control interface {#35-encoder-control-interface}

<!-- source: EN PDF p35; unit 257 -->

エンコーダとデコーダは異なるため、ユーザーは特定のパラメータを設定する必要があります。エンコーダでは、エンコード前にユーザーが制御インターフェイスを介してエンコーダ構成情報を設定する必要があります。

<!-- source: EN PDF p35; unit 258 -->

#### 3.5.1 コントロールと MppEncCfg {#351-control-and-mppenccfg}

<!-- source: EN PDF p35; unit 259 -->

MPPは、制御インタフェースのMPP_ENC_SET_CFG/MPP_ENC_GET_CFGコマンドによるエンコーダ情報を構成するためにカプセル化されたMppEncCfg構造を使用することを推奨します。

<!-- source: EN PDF p35; unit 260 -->

エンコーダのオプションとパラメータは構成可能であるため、固定構造を使用するとインターフェイス構造が頻繁に変更される傾向があり、その結果、インターフェイスのバイナリ互換性を確保できなくなり、バージョン管理が複雑になり、メンテナンスが大幅に増加します。

<!-- source: EN PDF p35; unit 261 -->

この問題を軽減するために、MppEncCfg はタイプとして (void *) を使用し、キー マップ設定に &lt;string-value&gt; を使用します。関数インターフェイスは s32/u32/s64/u64/ptr/st に分割され、対応するインターフェイス関数は次のように set および get の 2 つのグループに分割されます。

<!-- source: EN PDF p35; unit 262 -->

```text
MPP_RET mpp_enc_cfg_set_s32(MppEncCfg cfg, const char *name, RK_S32 val);
MPP_RET mpp_enc_cfg_set_u32(MppEncCfg cfg, const char *name, RK_U32 val);
MPP_RET mpp_enc_cfg_set_s64(MppEncCfg cfg, const char *name, RK_S64 val);
MPP_RET mpp_enc_cfg_set_u64(MppEncCfg cfg, const char *name, RK_U64 val);
MPP_RET mpp_enc_cfg_set_ptr(MppEncCfg cfg, const char *name, void *val);
MPP_RET mpp_enc_cfg_set_st(MppEncCfg cfg, const char *name, void *val);

MPP_RET mpp_enc_cfg_get_s32(MppEncCfg cfg, const char *name, RK_S32 *val);
MPP_RET mpp_enc_cfg_get_u32(MppEncCfg cfg, const char *name, RK_U32 *val);
MPP_RET mpp_enc_cfg_get_s64(MppEncCfg cfg, const char *name, RK_S64 *val);
MPP_RET mpp_enc_cfg_get_u64(MppEncCfg cfg, const char *name, RK_U64 *val);
MPP_RET mpp_enc_cfg_get_ptr(MppEncCfg cfg, const char *name, void **val);
MPP_RET mpp_enc_cfg_get_st(MppEncCfg cfg, const char *name, void *val);
```

<!-- source: EN PDF p35; unit 263 -->

文字列は通常[type:parameter]で定義されます。サポートされる文字列とパラメータの種類は次のとおりです。

<!-- source: EN PDF p36; unit 264 -->

| パラメータ文字列 | インターフェース | 実際のタイプ | 説明 |
| --- | --- | --- | --- |
| rc:モード | S32 | エムピー・エス・エルン・ルクモデ | ビットレート制御モードを指示します。, 現在、CBRとVBRをサポートしています: CBRは、定数ビットレートです,ビットレートモードを修正しました.固定ビットレートモードで, ターゲットビットレートは、決定的な役割を果たします. VBR は可変ビットレート、可変ビットレートモードです。可変ビットレートモードでは、最大ビットレートと最小ビットレートは決定的なロールを再生します。 FIX_QPは、デバッグとパフォーマンスの評価に用いられる固定QPモードです。 |
| rc:bps_targetの | S32 | RK_S32 | CBRモードでの目標コードレートを示します。 |
| rc:bps_maxの | S32 | RK_S32 | VBRモードの最高ビットレートを示します。 |
| rc:bps_minの | S32 | RK_S32 | VBR モードの最低ビット レートを示します。 |
| rc:fps_in_flexの | S32 | RK_S32 | 入力フレームレートが変数であるかを示すフラグビット。 デフォルトは 0 です。 0 は入力フレーム率が固定され、フレーム率計算方法は、僅かなフレームレートを示すことができる fps_in_num/fps_in_denom です。 1 は入力フレーム率が可変的であることを意味します。 可変フレームレートの場合、フレームレートは固定されず、対応するコードレート計算と割り当てルールは実際の時刻に応じて計算されます。 |
| rc:fps_in_flexの | S32 | RK_S32 | 入力フレームレートが変数であるかを示すフラグビット。 デフォルトは 0 です。 0 は入力フレーム率が固定され、フレーム率計算方法は、僅かなフレームレートを示すことができる fps_in_num/fps_in_denom です。 1 は入力フレーム率が可変的であることを意味します。 可変フレームレートの場合、フレームレートは固定されず、対応するコードレート計算と割り当てルールは実際の時刻に応じて計算されます。 |
| rc:fps_in_numの | S32 | RK_S32 | 入力フレームレートスコア値の数値をインデックス化します。例えば、0 はデフォルト 30fps を意味します。 |
| rc:fps_in_denomの | S32 | RK_S32 | 入力フレームレートの分数値の分数器部分を指示します。 0 が 1 の場合 |

<!-- source: EN PDF p36; unit 265 -->

![オリジナルテクニカルフィギュア、英語PDFページ 36](/docs/rockchip-mpp/assets/en-p036-figure-01.webp)

Figure コード/ログのコピー可能な転写 (ソース テキストは保持されます。実行可能であることを主張するものではありません):

```text
typedef enum MppEncRcMode_e {
    MPP_ENC_RC_MODE_VBR,
    MPP_ENC_RC_MODE_CBR,
    MPP_ENC_RC_MODE_FIXQP,
    MPP_ENC_RC_MODE_AVBR,
    MPP_ENC_RC_MODE_BUTT
} MppEncRcMode;
```

<!-- source: EN PDF p37; unit 266 -->

| パラメータ文字列 | インターフェース | 実際のタイプ | 説明 |
| --- | --- | --- | --- |
| rc:fps_out_flexの | S32 | RK_S32 | 出力フレームレートが変数であるかを示すフラグ。 デフォルトは 0 です。 0 は出力フレーム率が固定され、フレームレート計算方法は、僅かなフレームレートを示すことができる fps_out_num/fps_out_denom です。 1 は出力フレーム率が可変的であることを意味します。 可変フレームレートの場合、フレームレートは固定されず、実際の時刻に応じて対応するコードストリーム出力時間が計算されます。 |
| rc:fps_out_numの | S32 | RK_S32 | 出力フレームレートスコアの数値子部分を 0 のような表示します。デフォルト 30fps です。 |
| rc:fps_out_denomの | S32 | RK_S32 | 出力フレームレートスコア値のデノミネーター部分を指示します。 0 が 1 の場合 |
| rc:gop(ゴップ) |  | RK_S32 | 映像グループを指すと、つまり2つのIフレーム間の間隔は、次の意味です。 0 インチは 1 つのフレームだけある、他のフレームは P フレーム 1 の 1 の 1 人の 1 人すべての I のフレーム 2 の人です順序を囲む I P I の P の I の P の I の P の 1 のフレームです。 従って、 は 1 つは 1 のフレームの 1 の 1 の 1 のフレームすべて 1 の 1 のフレームの 1 人です。 従って、 は 2 つは I のフレームの 1 の 1 つだけあります。 のフレームは、他のフレームは P のフレームは 1 です。 は、 つは、 のフレームの 1 の 1 のフレームのフレームのフレームのフレームのフレームの 2 は、... 3 つは、シーケンスは I P I P P I P P P P P P P P P P P P P P P P P P P P P P P P P P P P P P P P P P P P P P P P P P P P P P P P P P P P P P P P P P P P P P P P P P P P P P P P P P P P P P P P P P P P P P P P P P P P P P P P P P P P P P P P P P P P P P P P P P P P P P P P P P P P P P P P P P P P P P P P P P P P P P P P P P P P P P P P P P P P P P P P P P P P P P P P P P P P P P ... 一般的に、入力フレームレートの整数として、gop が選択されます。 |
| rc:max_reenc_timesの | U32 | RK_U32 | 画像のフレームの最大記録時間。 |
| プレプ:幅 | S32 | RK_S32 | 入力画像の水平方向、ピクセル単位でピクセル数を示します。 |
| プレプ:高さ | S32 | RK_S32 | 入力画像の縦方向のピクセル数、ピクセル単位で表示します。 |
| プレプ:hor_stride | S32 | RK_S32 | 入力画像の縦方向にある2つの隣接線間の距離をバイト単位で示します。 |
| プレプ:ver_stride | S32 | RK_S32 | 入力画像コンポーネント間の行数を指し、単位は1です。 |

<!-- source: EN PDF p38; unit 267 -->

| パラメータ文字列 | インターフェース | 実際のタイプ | 説明 |
| --- | --- | --- | --- |
| プレプ:フォーマット | S32 | MppFrameFormat(MppFrameFormat)の仕様 | 入力イメージカラースペースフォーマットとメモリレイアウトを表します。 |
| prep:色 | S32 | MppFrameColorSpaceの特長 | 入力画像データの色空間範囲を表します。 |
| 準備:範囲 | S32 | MppFrameColorRangeの特長 | 入力イメージがフルレンジか限界範囲であるかどうかを示します |
| prep:回転 | S32 | MppEncRotationCfg(エムピー・エス・エルン) | 入力イメージの回転属性を表し、デフォルトは0で、回転なしです。 |
| prep:ミロリング | S32 | RK_S32 | 入力イメージのミラーリング属性を指示します。デフォルトはミラーリングしません。 |

<!-- source: EN PDF p38; unit 268 -->

![オリジナルテクニカルフィギュア、英語PDFページ 38](/docs/rockchip-mpp/assets/en-p038-figure-01.webp)

Figure コード/ログのコピー可能な転写 (ソース テキストは保持されます。実行可能であることを主張するものではありません):

```text
typedef enum {
    MPP_FMT_YUV420SP       = (MPP_FRAME_FMT_YUV + 0),  /* YYYY... UV... (NV12)       */
    /*
     * A rockchip specific pixel format, without gap between pixel against
     * the P010_10LE/P010_10BE
     */
    MPP_FMT_YUV420SP_10BIT = (MPP_FRAME_FMT_YUV + 1),
    MPP_FMT_YUV422SP       = (MPP_FRAME_FMT_YUV + 2),  /* YYYY... UVUV... (NV16)     */
    MPP_FMT_YUV422SP_10BIT = (MPP_FRAME_FMT_YUV + 3),  ///< Not part of ABI
    MPP_FMT_YUV420P        = (MPP_FRAME_FMT_YUV + 4),  /* YYYY... U...V... (I420)    */
    MPP_FMT_YUV420SP_VU    = (MPP_FRAME_FMT_YUV + 5),  /* YYYY... VUVUVU... (NV21)   */
    MPP_FMT_YUV422P        = (MPP_FRAME_FMT_YUV + 6),  /* YYYY... UUU...VVV... (422P) */
    MPP_FMT_YUV422SP_VU    = (MPP_FRAME_FMT_YUV + 7),  /* YYYY... VUVUVU... (NV61)   */
    MPP_FMT_YUV422_YUYV    = (MPP_FRAME_FMT_YUV + 8),  /* YUYVYUYV... (YUY2)        */
    MPP_FMT_YUV422_UYVY    = (MPP_FRAME_FMT_YUV + 9),  /* UYVYUYVY... (UYVY)        */
    MPP_FMT_YUV422_YVYU    = (MPP_FRAME_FMT_YUV + 10), /* YVYUYVYU... (YVYU)        */
    MPP_FMT_YUV422_VYUY    = (MPP_FRAME_FMT_YUV + 11), /* VYUYVYUY... (VYUY)        */
    MPP_FMT_YUV400         = (MPP_FRAME_FMT_YUV + 12), /* YYYY...                   */
    MPP_FMT_YUV440SP       = (MPP_FRAME_FMT_YUV + 13), /* YYYY... UVUV...           */
    MPP_FMT_YUV411SP       = (MPP_FRAME_FMT_YUV + 14), /* YYYY... UV...             */
    MPP_FMT_YUV444SP       = (MPP_FRAME_FMT_YUV + 15), /* YYYY... UVUVUVUV...       */
    MPP_FMT_YUV444P        = (MPP_FRAME_FMT_YUV + 16), /* YYYY... UUUU... VVVV...   */
    MPP_FMT_YUV_BUTT,

    MPP_FMT_RGB565         = (MPP_FRAME_FMT_RGB + 0),  /* 16-bit RGB */
    MPP_FMT_BGR565         = (MPP_FRAME_FMT_RGB + 1),  /* 16-bit RGB */
    MPP_FMT_RGB555         = (MPP_FRAME_FMT_RGB + 2),  /* 15-bit RGB */
    MPP_FMT_BGR555         = (MPP_FRAME_FMT_RGB + 3),  /* 15-bit RGB */
    MPP_FMT_RGB444         = (MPP_FRAME_FMT_RGB + 4),  /* 12-bit RGB */
    MPP_FMT_BGR444         = (MPP_FRAME_FMT_RGB + 5),  /* 12-bit RGB */
    MPP_FMT_RGB888         = (MPP_FRAME_FMT_RGB + 6),  /* 24-bit RGB */
    MPP_FMT_BGR888         = (MPP_FRAME_FMT_RGB + 7),  /* 24-bit RGB */
    MPP_FMT_RGB101010      = (MPP_FRAME_FMT_RGB + 8),  /* 30-bit RGB */
    MPP_FMT_BGR101010      = (MPP_FRAME_FMT_RGB + 9),  /* 30-bit RGB */
    MPP_FMT_ARGB8888       = (MPP_FRAME_FMT_RGB + 10), /* 32-bit RGB */
    MPP_FMT_ABGR8888       = (MPP_FRAME_FMT_RGB + 11), /* 32-bit RGB */
    MPP_FMT_BGRA8888       = (MPP_FRAME_FMT_RGB + 12), /* 32-bit RGB */
    MPP_FMT_RGBA8888       = (MPP_FRAME_FMT_RGB + 13), /* 32-bit RGB */
    MPP_FMT_RGB_BUTT,

    MPP_FMT_BUTT,
} MppFrameFormat;
```

<!-- source: EN PDF p38; unit 269 -->

![オリジナルテクニカルフィギュア、英語PDFページ 38](/docs/rockchip-mpp/assets/en-p038-figure-02.webp)

Figure コード/ログのコピー可能な転写 (ソース テキストは保持されます。実行可能であることを主張するものではありません):

```text
/*
 * MPEG vs JPEG YUV range.
 */
typedef enum {
    MPP_FRAME_RANGE_UNSPECIFIED = 0,
    MPP_FRAME_RANGE_MPEG        = 1,    ///< the normal 219*2^(n-8) "MPEG" YUV ranges
    MPP_FRAME_RANGE_JPEG        = 2,    ///< the normal     2^n-1   "JPEG" YUV ranges
    MPP_FRAME_RANGE_NB,                ///< Not part of ABI
} MppFrameColorRange;
```

<!-- source: EN PDF p38; unit 270 -->

![オリジナルテクニカルフィギュア、英語PDFページ 38](/docs/rockchip-mpp/assets/en-p038-figure-03.webp)

Figure コード/ログのコピー可能な転写 (ソース テキストは保持されます。実行可能であることを主張するものではありません):

```text
/*
 * input frame rotation parameter
 * 0 - disable rotation
 * 1 - 90 degree
 * 2 - 180 degree
 * 3 - 270 degree
 */
typedef enum MppEncRotationCfg_t {
    MPP_ENC_ROT_0,
    MPP_ENC_ROT_90,
    MPP_ENC_ROT_180,
    MPP_ENC_ROT_270,
    MPP_ENC_ROT_BUTT
} MppEncRotationCfg;
```

<!-- source: EN PDF p38; unit 271 -->

![オリジナルテクニカルフィギュア、英語PDFページ 38](/docs/rockchip-mpp/assets/en-p038-figure-04.webp)

Figure コード/ログのコピー可能な転写 (ソース テキストは保持されます。実行可能であることを主張するものではありません):

```text
/*
 * input frame mirroring parameter
 * 0 - disable mirroring
 * 1 - horizontal mirroring
 * 2 - vertical mirroring
 */
```

<!-- source: EN PDF p39; unit 272 -->

| パラメータ文字列 | インターフェース | 実際のタイプ | 説明 |
| --- | --- | --- | --- |
| 型番:type | S32 | MppCodingType(MppCodingType)の仕様 | MppCtx 初期化関数 mpp_init のパラメーターと一致する必要がある MppEncCodecCfg に対応するプロトコルタイプを示します。 |
| h264:stream_type | S32 | RK_S32 | 入力H.264ストリーム形式を指示し、デフォルトは0です。 0-indicates Annex B フォーマット、つまり 00 00 01 の開始コードを追加しました。 1 は、開始コードなしでフォーマットを指示します。 現時点では内部の固定フォーマットはAnex Bのフォーマットです |
| h264:プロフィール | S32 | RK_S32 | SPSのprofile_idcパラメータ:66インチベースラインプロファイル。 77 個のインサイダーの主プロフィール。 100 インチハイプロファイル |
| h264:レベル | S32 | RK_S32 | SPS の level_idc パラメータを指示します。 一方、10はレベル1.010 / 11/12/13を表す – qcif@15fps / cif@7.5fps / cif@15fps / cif@30fps 20 / 22 – cif@30fps / Half-D1@25fps / D1@12.5fps 30/31/32 – D1@25fps / 720p@30fps / 720p@60fps 40/41/42 – 1080p@30fps / 1080p@30fps / 1080p@30fps / 1080p@30fps / 1080p@30fps / 1080p@30fps / 1080p@60fps 50/51/52 – 4K@30fps/4K@30fps/4K@60fps 一般的な構成は、要件を満たすレベル4.1です。 |
| h264:cabac_en | S32 | RK_S32 | エンコーダーで使われるエントロピーエンコード形式を 0 – CAVLC,適応型可変長コーディング。 1 – CABAC, 適応性アリンスプログラミング. |
| h264:cabac_idc | S32 | RK_S32 | cabac_init_idc は、プロトコルの構文で、cabac_en が 1 の場合有効で、有効な値は 0~2 となります。 |
| 寸法:mm×mm×mm×mm×mm×mm×mm×mm×mm×mm×mm×mm×mm×mm×mm×mm×mm×mm×mm×mm×mm×mm×mm×mm×mm×mm×mm×mm×mm×mm×mm×mm×mm×mm×mm×mm×mm×mm×mm×mm×mm×mm×mm×mm×mm×mm×mm×mm×mm×mm×mm×mm×mm×mm×mm×mm×mm×mm×mm×mm×mm×mm×mm×mm×mm×mm×mm×mm×mm×mm×mm×mm×mm×mm×mm×mm×mm×mm×mm×mm×mm×mm×mm×mm×mm×mm×mm×mm×mm×mm×mm×mm×mm×mm×mm×mm×mm×mm×mm×mm×mm×mm×mm×mm×mm×mm×mm×mm×mm×mm×mm×mm×mm×mm×mm×mm×mm×mm×mm×mm×mm×mm×mm×mm×mm×mm×mm×mm×mm×mm×mm×mm×mm×mm×mm×mm×mm×mm×mm×mm×mm×mm×mm×mm×mm×mm×mm×mm×mm×mm×mm×mm×mm×mm×mm×mm×mm×mm×mm | S32 | RK_S32 | 8x8 変換を指示すると、プロトコルの構文にフラグが有効になります。 |

<!-- source: EN PDF p39; unit 273 -->

![オリジナルテクニカルフィギュア、英語PDF 39ページ](/docs/rockchip-mpp/assets/en-p039-figure-01.webp)

Figure コード/ログのコピー可能な転写 (ソース テキストは保持されます。実行可能であることを主張するものではありません):

```text
typedef enum {
    MPP_VIDEO_CodingUnused,                 /**< Value when coding is N/A */
    MPP_VIDEO_CodingAutoDetect,             /**< Autodetection of coding type */
    MPP_VIDEO_CodingMPEG2,                  /**< AKA: H.262 */
    MPP_VIDEO_CodingH263,                   /**< H.263 */
    MPP_VIDEO_CodingMPEG4,                  /**< MPEG-4 */
    MPP_VIDEO_CodingWMV,                    /**< Windows Media Video (WMV1,WMV2,WMV3)*/
    MPP_VIDEO_CodingRV,                     /**< all versions of Real Video */
    MPP_VIDEO_CodingAVC,                    /**< H.264/AVC */
    MPP_VIDEO_CodingMJPEG,                  /**< Motion JPEG */
    MPP_VIDEO_CodingVP8,                    /**< VP8 */
    MPP_VIDEO_CodingVP9,                    /**< VP9 */
    MPP_VIDEO_CodingVC1 = 0x01000000,       /**< Windows Media Video (WMV1,WMV2,WMV3)*/
    MPP_VIDEO_CodingFLV1,                   /**< Sorenson H.263 */
    MPP_VIDEO_CodingDIVX3,                  /**< DIVX3 */
    MPP_VIDEO_CodingVP6,
    MPP_VIDEO_CodingHEVC,                   /**< H.265/HEVC */
    MPP_VIDEO_CodingAVSPLUS,                /**< AVS+ */
    MPP_VIDEO_CodingAVS,                    /**< AVS profile=0x20 */
    MPP_VIDEO_CodingAVS2,                   /**< AVS2 */
    MPP_VIDEO_CodingAV1,                    /**< av1 */
    MPP_VIDEO_CodingKhronosExtensions = 0x6F000000, /**< Reserved region for introducing Khronos Standard Extensions */
    MPP_VIDEO_CodingVendorStartUnused = 0x7F000000, /**< Reserved region for introducing Vendor Extensions */
    MPP_VIDEO_CodingMax = 0x7FFFFFFF
} MppCodingType;
```

<!-- source: EN PDF p39; unit 274 -->

![オリジナルテクニカルフィギュア、英語PDF 39ページ](/docs/rockchip-mpp/assets/en-p039-figure-02.webp)

Figure コード/ログのコピー可能な転写 (ソース テキストは保持されます。実行可能であることを主張するものではありません):

```text
typedef enum h264_profile_t {
    H264_PROFILE_FREXT_CAVLC444 = 44,  //!< YUV 4:4:4/14 "CAVLC 4:4:4"
    H264_PROFILE_BASELINE      = 66,  //!< YUV 4:2:0/8 "Baseline"
    H264_PROFILE_MAIN          = 77,  //!< YUV 4:2:0/8 "Main"
    H264_PROFILE_EXTENDED      = 88,  //!< YUV 4:2:0/8 "Extended"
    H264_PROFILE_HIGH          = 100, //!< YUV 4:2:0/8 "High"
    H264_PROFILE_HIGH10        = 110, //!< YUV 4:2:0/10 "High 10"
    H264_PROFILE_HIGH422       = 122, //!< YUV 4:2:2/10 "High 4:2:2"
    H264_PROFILE_HIGH444       = 244, //!< YUV 4:4:4/14 "High 4:4:4"
    H264_PROFILE_MVC_HIGH      = 118, //!< YUV 4:2:0/8 "Multiview High"
    H264_PROFILE_STEREO_HIGH   = 128  //!< YUV 4:2:0/8 "Stereo High"
} H264Profile;
```

<!-- source: EN PDF p40; unit 275 -->

|  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- |
|  | パラメータ文字列 | インターフェース | 実際のタイプ | 説明 |  |
|  | h264:const_intra | S32 | RK_S32 | 0 - クローズ、ベースライン/メイン プロファイルの固定クローズ。 |  |
|  | h264:scaling_list | S32 | RK_S32 | 1 - 有効にします。ハイプロファイルで有効にするように選択可能。 |  |
|  | h264:cb_qp_offset | S32 | RK_S32 | プロトコルの構文で、constrained_intra_pred_modeモードがフラグを有効にしていることを意味します。 |  |
|  | h264:cr_qp_offset | S32 | RK_S32 | 0-はオフ、1-はオンです。 |  |
|  | h264:dblk_disable | S32 | RK_S32 | プロトコルの構文で scaling_list_matrix モードを表現 |  |
|  | h264:dblk_alpha | S32 | RK_S32 | 0 - フラット マトリックス、1 - デフォルト マトリックス。 |  |
|  | h264:dblk_beta | S32 | RK_S32 | プロトコルの構文で deblock_offset_beta 値を示します。 |  |
|  | h264:qp_init | S32 | RK_S32 | 有効な範囲は [-6, 6] です。 |  |
|  | h264:qp_max | S32 | RK_S32 | 初期の QP 値を示します。 通常の状況下では設定しないでください。 |  |
|  | h264:qp_min | S32 | RK_S32 | QP の最大値を示す場合は、通常の状況下で設定しないでください。 |  |
|  | h264:qp_max_i | S32 | RK_S32 | 最小QP値を示すため、通常の状況下では設定しないでください。 |  |
|  | h264:qp_min_i | S32 | RK_S32 | 最大の I フレーム QP 値を示します。 通常の状況下では設定しないでください。 |  |
|  | h264:qp_step | S32 | RK_S32 | 最小値の I フレーム QP 値を示します。 通常の状況下では設定しないでください。 |  |
|  | h265:プロフィール | S32 | RK_S32 | 隣接するフレーム間でフレームレベルのQP変更の広さを示します。 |  |
|  | h265:レベル | S32 | RK_S32 | VPS の profile_idc パラメータ: |  |
|  | h265:scaling_list | S32 | RK_S32 | 1に固定、メインプロファイル |  |
|  | h265:cb_qp_offset | S32 | RK_S32 | VPS の level_idc パラメータを表します |  |
|  | h265:cr_qp_offset | S32 | RK_S32 | プロトコルの構文で scaling_list_matrix モードを表現 |  |
|  | h265:dblk_disable | S32 | RK_S32 | 0 - フラット マトリックス、1 - デフォルト マトリックス。 |  |
|  | h265:dblk_alpha | S32 | RK_S32 | プロトコルの構文で chroma_cb_qp_offset 値を示します。 |  |
|  | h265:dblk_beta | S32 | RK_S32 | 有効な範囲は [-12, 12] です。 |  |
|  | h265:qp_init | S32 | RK_S32 | プロトコルの構文で chroma_cr_qp_offset 値を示します。 |  |
|  | h265:qp_max | S32 | RK_S32 | 有効な範囲は [-12, 12] です。 |  |
|  | h265:qp_min | S32 | RK_S32 | プロトコルの構文で deblock_disable フラグを指示し、有効な範囲は [0, 2] です。 |  |
|  |  |  |  |  |  |

<!-- source: EN PDF p41; unit 276 -->

| パラメータ文字列 | インターフェース | 実際のタイプ | 説明 |
| --- | --- | --- | --- |
| h265:qp_max_i | S32 | RK_S32 | 0 – ブロック解除が有効になります。 |
| h265:qp_min_i | S32 | RK_S32 | 最小値の I フレーム QP 値を示します。 通常の状況下では設定しないでください。 |
| h265:qp_step | S32 | RK_S32 | 隣接するフレーム間でフレームレベルのQP変更の広さを示します。 |
| h265:qp_delta_ip | S32 | RK_S32 | Iフレームと前のPフレームのQPの違いを示します。 |
| jpeg: 量子 | S32 | RK_S32 | JPEGエンコーダで使われる量子化パラメータの値をインテグレーションします。 エンコーダは、全11レベルの量子化係数テーブルを持ち、0から10まで、画質が悪いから良いです。 |
| 分裂:モード | U32 | MppEncSplitModeの特長 | H.264/H.265 プロトコル 0 のスライス分割モードを出力します。 1– BY_BYTEは切れ目のサイズに従って切れを分裂します。 2– BY_CTUは、マクロブロックやCTUの数に応じてスライスを分割します。 |
| 分裂:arg | U32 | RK_U32 | スライスの切断パラメータ:BY_BYTEモードでは、パラメータは各スライスの最大サイズを示します。 BY_CTU モードでは、各スライスに含まれるマクロブロックやCTU の数を示します。 |

<!-- source: EN PDF p41; unit 277 -->

![オリジナルテクニカルフィギュア、英語PDFページ41](/docs/rockchip-mpp/assets/en-p041-figure-01.webp)

Figure コード/ログのコピー可能な転写 (ソース テキストは保持されます。実行可能であることを主張するものではありません):

```text
typedef enum MppEncSplitMode_e {
    MPP_ENC_SPLIT_NONE,
    MPP_ENC_SPLIT_BY_BYTE,
    MPP_ENC_SPLIT_BY_CTU,
} MppEncSplitMode;
```

<!-- source: EN PDF p41; unit 278 -->

他の文字列とパラメータは後で展開されます。

<!-- source: EN PDF p41; unit 279 -->

#### 3.5.2 その他のコマンドの制御 {#352-control-other-commands}

<!-- source: EN PDF p41; unit 280 -->

rk_mpi_cmd.h ファイルで定義されている MpiCmd 列挙型は、制御インターフェイス コマンド ワードを定義します。ここで、エンコーダおよびエンコード プロセスに関連するコマンドは次のとおりです。

<!-- source: EN PDF p42; unit 281 -->

![オリジナルテクニカルフィギュア、英語PDFページ 42](/docs/rockchip-mpp/assets/en-p042-figure-01.webp)

Figure コード/ログのコピー可能な転写 (ソース テキストは保持されます。実行可能であることを主張するものではありません):

```text
MPP_ENC_CMD_BASE              = CMD_MODULE_CODEC | CMD_CTX_ID_ENC,
/* basic encoder setup control */
MPP_ENC_SET_CFG,              /* set MppEncCfg structure */
MPP_ENC_GET_CFG,              /* get MppEncCfg structure */
MPP_ENC_SET_PREP_CFG,         /* deprecated set MppEncPrepCfg structure, use MPP_ENC_SET_CFG instead */
MPP_ENC_GET_PREP_CFG,         /* deprecated get MppEncPrepCfg structure, use MPP_ENC_GET_CFG instead */
MPP_ENC_SET_RC_CFG,           /* deprecated set MppEncRcCfg structure, use MPP_ENC_SET_CFG instead */
MPP_ENC_GET_RC_CFG,           /* deprecated get MppEncRcCfg structure, use MPP_ENC_GET_CFG instead */
MPP_ENC_SET_CODEC_CFG,        /* deprecated set MppEncCodecCfg structure, use MPP_ENC_SET_CFG instead */
MPP_ENC_GET_CODEC_CFG,        /* deprecated get MppEncCodecCfg structure, use MPP_ENC_GET_CFG instead */
/* runtime encoder setup control */
MPP_ENC_SET_IDR_FRAME,        /* next frame will be encoded as intra frame */
MPP_ENC_SET_OSD_LEGACY_0,     /* deprecated */
MPP_ENC_SET_OSD_LEGACY_1,     /* deprecated */
MPP_ENC_SET_OSD_LEGACY_2,     /* deprecated */
MPP_ENC_GET_HDR_SYNC,         /* get vps / sps / pps which has better sync behavior parameter is MppPacket */
MPP_ENC_GET_EXTRA_INFO,       /* deprecated */
MPP_ENC_SET_SEI_CFG,          /* SEI: Supplement Enhancement Information, parameter is MppSeiMode */
MPP_ENC_GET_SEI_DATA,         /* SEI: Supplement Enhancement Information, parameter is MppPacket */
MPP_ENC_PRE_ALLOC_BUFF,       /* allocate buffers before encoding */
MPP_ENC_SET_QP_RANGE,         /* used for adjusting qp range, the parameter can be 1 or 2 */
MPP_ENC_SET_ROI_CFG,          /* set MppEncROICfg structure */
MPP_ENC_SET_CTU_QP,           /* for H265 Encoder,set CTU's size and QP */
```

<!-- source: EN PDF p42; unit 282 -->

MPP_ENC_CMD_BASE から MPP_ENC_CMD_END までのコマンドは、エンコーダの制御インタフェースコマンドです。その中で、MPP_ENC_SET/GET_CFG 設定コマンドが 3.5.1 で基本的な構成コマンドとして導入されました。コマンドの残りの部分は、以下の記述で書かれており、コマンドはエンコードハードウェアと一部のハードウェアサポートに関連しています。

<!-- source: EN PDF p42; unit 283 -->

現時点では、MPPがサポートするエンコーダハードウェアは、vepuシリーズとrkvencシリーズに分けられます。 vepuシリーズは、H.264エンコーディング、vp8エンコーディング、jpegエンコーディングをサポートしています。ほとんどのRKチップで装備されています。 rkvencシリーズは、H.264エンコーディングのみをサポートしており、現在ではRV1109/RV1126 SoCでしか利用できず、vepuシリーズよりも多くのエンコーディング機能をサポートしています。

<!-- source: EN PDF p42; unit 284 -->

いくつかの CMD コマンドの簡単な説明:

<!-- source: EN PDF p42; unit 285 -->

MPP_ENC_SET_PREP_CFG/ MPP_ENC_GET_PREP_CFG MPP_ENC_SET_RC_CFG/ MPP_ENC_GET_RC_CFG MPP_ENC_SET_CODEC_CFG/ MPP_ENC_GET_CODEC_CFG

<!-- source: EN PDF p42; unit 286 -->

非推奨のコマンドは、上位互換性のために予約されているため、使用しないでください。

<!-- source: EN PDF p42; unit 287 -->

MPP_ENC_SET_IDR_FRAME

<!-- source: EN PDF p42; unit 288 -->

コマンドパラメータはありません。エンコーダに IDR フレームを要求するために使用されます。エンコーダはリクエストを受信した後、次のフレームを IDR フレームにエンコードします。すべてのハードウェアがサポートされています。

<!-- source: EN PDF p42; unit 289 -->

MPP_ENC_SET_OSD_LEGACY_0 MPP_ENC_SET_OSD_LEGACY_1 MPP_ENC_SET_OSD_LEGACY_2

<!-- source: EN PDF p42; unit 290 -->

非推奨のコマンドは、上位互換性のために予約されているため、使用しないでください。

<!-- source: EN PDF p42; unit 291 -->

MPP_ENC_GET_HDR_SYNC/ MPP_ENC_GET_EXTRA_INFO

<!-- source: EN PDF p42; unit 292 -->

ストリームヘッダーデータを個別に取得するために使用されるコマンド。MPP_ENC_GET_EXTRA_INFOは古いコマンドで、推奨されません。

<!-- source: EN PDF p42; unit 293 -->

MPP_ENC_GET_HDR_SYNCの入力パラメータはMppPacketです。外部ユーザーがスペースを割り当て、MppPacketとしてカプセル化し、エンコーダに制御する必要があります。 コントロールインターフェイスが返ったら、データコピーが完成し、スレッドは安全です。 呼び出しタイミングは、エンコーダの基本構成が完了した後です。 ユーザーは、手動でMppPacket.MPP_ENC_GET_EXTRA_INFOの入力パラメータを解放する必要があります。 MPPPEPは、MPPが取得され、MPPQTが内部で取得されるべきではありません。

<!-- source: EN PDF p43; unit 294 -->

マルチスレッドの場合、MPP_ENC_GET_EXTRA_INFOコマンドで取得したMppPacketは、読みながら他の制御によって変更される可能性があるため、このコマンドはスレッドセーフではなく、古いvpu_apiとの互換性にのみ使用されます。 再度使用しないでください。

<!-- source: EN PDF p43; unit 295 -->

MPP_ENC_SET_SEI_CFG/MPP_ENC_GET_SEI_DATA

<!-- source: EN PDF p43; unit 296 -->

非推奨のコマンドは、上位互換性のために予約されているため、使用しないでください。

<!-- source: EN PDF p43; unit 297 -->

MPP_ENC_PRE_ALLOC_BUFF/MPP_ENC_SET_QP_RANGE/MPP_ENC_SET_ROI_CFG/ MPP_ENC_SET_CTU_QP

<!-- source: EN PDF p43; unit 298 -->

非推奨のコマンドは、上位互換性のために予約されているため、使用しないでください。

<!-- source: EN PDF p43; unit 299 -->

MPP_ENC_GET_RC_API_ALL

<!-- source: EN PDF p43; unit 300 -->

現在 MPP でサポートされているレート制御戦略の API 情報を取得し、RcApiQueryAll* ポインターを入力し、戻るときに構造体の内容を記入します。

<!-- source: EN PDF p43; unit 301 -->

MPP_ENC_GET_RC_API_BY_TYPE

<!-- source: EN PDF p43; unit 302 -->

指定された MppCodingType タイプのすべてのレート制御ストラテジの API 情報を取得し、RcApiQueryType* ポインターを入力して MppCodingType を指定すると、構造体の内容が返されるときに埋められます。

<!-- source: EN PDF p43; unit 303 -->

MPP_ENC_SET_RC_API_CFG

<!-- source: EN PDF p43; unit 304 -->

外部レート制御戦略 API を登録し、RcImplApi* ポインタを入力します。この構造体の関数ポインタは、レート制御戦略プラグインの動作を定義します。登録後のレート制御戦略は、クエリしてアクティブ化できます。

<!-- source: EN PDF p43; unit 305 -->

MPP_ENC_GET_RC_API_CURRENT

<!-- source: EN PDF p43; unit 306 -->

現在使用されているレート制御戦略の API 情報を返し、RcApiBrief* ポインタを入力すると、戻るときに構造体の内容が埋められます。

<!-- source: EN PDF p43; unit 307 -->

MPP_ENC_SET_RC_API_CURRENT

<!-- source: EN PDF p43; unit 308 -->

指定された名前のレート コントロール ストラテジ API をアクティブにし、RcApiBrief* ポインターを入力すると、エンコーダーは RcApiBrief 内の指定された文字列名のレート コントロール ストラテジ API を検索し、それを現在のレート コントロール ストラテジとしてアクティブにします。

<!-- source: EN PDF p43; unit 309 -->

MPP_ENC_SET_HEADER_MODE/MPP_ENC_GET_HEADER_MODE

<!-- source: EN PDF p43; unit 310 -->

H.264/H.265エンコーダの SEI デバッグ情報出力方法の設定と取得。 デバッグスイッチは、将来的に環境変数に置き換えられます。 使用しないでください

<!-- source: EN PDF p43; unit 311 -->

MPP_ENC_SET_SPLIT/ MPP_ENC_GET_SPLIT

<!-- source: EN PDF p43; unit 312 -->

H.264/H265 エンコーダのスライス分割構成情報の設定および取得は、MppEncCfg の Split:mode および Split:arg に置き換えられていますが、使用しません。

<!-- source: EN PDF p43; unit 313 -->

MPP_ENC_SET_REF_CFG

<!-- source: EN PDF p43; unit 314 -->

エンコーダのアドバンストリファレンスフレームモードを設定します。デフォルトでは、構成は必要ありません。これは、長期参照フレームと短期参照フレームの参照関係モードを設定する必要がある場合に使用されます。特別な参照関係モードを設定するために使用されます。より文書化された高度なインターフェイスです。

<!-- source: EN PDF p43; unit 315 -->

MPP_ENC_SET_OSD_PLT_CFG

<!-- source: EN PDF p44; unit 316 -->

コマンドパラメータは、KrvencシリーズのハードウェアのOSDパレットを構成するために使用されるMppEncOSDPltです。 rkvencシリーズのハードウェアのOSDパレットを設定するために使用されます。 コマンドパラメータはMppEncOSDPltです。 通常、エンコーディングの始まりに一度だけ構成され、エンコーディングプロセス全体が均一パレットを使用します。 RV1109 / RV1126シリーズのみがサポートされています。

<!-- source: EN PDF p44; unit 317 -->

MPP_ENC_GET_OSD_PLT_CFG

<!-- source: EN PDF p44; unit 318 -->

別にコードストリームヘッダーデータを取得するために使用されます。それらの中で、MPP_ENC_GET_EXTRA_INFOは古いコマンドであり、使用には推奨されません。

<!-- source: EN PDF p44; unit 319 -->

MPP_ENC_SET_OSD_DATA_CFG

<!-- source: EN PDF p44; unit 320 -->

コマンドパラメータは、rkvencシリーズのハードウェアのOSDデータを構成するために使用されるMppEncOSDDataです。 rkvencシリーズのハードウェアのOSDデータを構成するために使用される、コマンドパラメータはMppEncOSDDataです。すべてのフレームを設定し、各フレームがエンコードされた後に再構成する必要があります。このコマンドはMppMetaでKEY_OSD_DATAに置き換えられ、もはや使用されていません。

<!-- source: EN PDF p44; unit 321 -->

### 3.6 エンコーダ使用上のポイント {#36-key-points-on-encoder-usage}

<!-- source: EN PDF p44; unit 322 -->

#### 3.6.1 入力画像の幅と高さおよびストライド {#361-width-and-height-of-input-image-and-stride}

<!-- source: EN PDF p44; unit 323 -->

エンコーダの入力画像の幅と高さの設定は、メモリ内の画像データの配置と一致する必要があります。 1920x1080 サイズ YUV420 イメージコーディングを例にとり、図7 MppFrameの重要なパラメータの説明を参照して、2つのケースが次の通りあると仮定します。

<!-- source: EN PDF p44; unit 324 -->

![オリジナルテクニカルフィギュア、英語PDFページ 44](/docs/rockchip-mpp/assets/en-p044-figure-01.webp)

<!-- source: EN PDF p45; unit 325 -->

![オリジナルテクニカルフィギュア、英語PDFページ 45](/docs/rockchip-mpp/assets/en-p045-figure-01.webp)

<!-- source: EN PDF p45; unit 326 -->

図18 エンコーダ入力フレームメモリ配置

<!-- source: EN PDF p45; unit 327 -->

左の場合: 輝度コンポーネントの幅は 1920、高さは 1080、輝度データと色差データは直接接続されておらず、中央に 8 つの空白行があります。

<!-- source: EN PDF p45; unit 328 -->

この場合、水平ストライドは 1920、垂直ストライドは 1088 です。アプリケーションはスペースを割り当て、1920*1088*3\/2 のサイズでデータを書き込む必要があります。幅1920、高さ1080、水平ストライド1920、垂直ストライド1088の構成を使用します。つまり、正常にエンコードできます。

<!-- source: EN PDF p45; unit 329 -->

右の場合: 輝度コンポーネントの幅は 1920、高さは 1080 です。輝度データと色差データは直接接続されており、途中に空白行はありません。

<!-- source: EN PDF p45; unit 330 -->

この場合、横ストライドは1920、縦ストライドは1080ですが、エンコーダは16アライメントでデータにアクセスするため、輝度の下端データを読み込む際に彩度部分も読み取られてしまい、彩度の下端が読み取られてしまいます。データはクロマ データから読み取られるため、ユーザーは追加のスペースを提供する必要があります。ここでのスペースは、エンコーダーが未割り当てスペースにアクセスしないようにするための 1920*1080*3\/2+1920*4 パディングです。

<!-- source: EN PDF p45; unit 331 -->

#### 3.6.2 エンコーダ制御情報の入力方法と拡張 {#362-encoder-control-information-input-method-and-expansion}

<!-- source: EN PDF p45; unit 332 -->

エンコーダ制御情報を入力するには 2 つの方法があります。

<!-- source: EN PDF p45; unit 333 -->

1 つは、コード レート設定、幅と高さの設定などのグローバル制御情報で、エンコーダとエンコード プロセス全体に影響します。もう 1 つは、フレームごとの OSD 構成情報、ユーザー データ情報などの一時的な制御情報であり、単一フレームのエンコード プロセスにのみ作用します。

<!-- source: EN PDF p45; unit 334 -->

第１のタイプの制御情報は主に制御インターフェースを通じて構成され、第２のタイプの制御情報は主にＭｐｐＦｒａｍｅによって搬送されるＭｐｐＭｅｔａインターフェースを通じて構成される。

<!-- source: EN PDF p45; unit 335 -->

今後の制御情報の拡張は、この 2 つのルールに従って行われます。

<!-- source: EN PDF p46; unit 336 -->

#### 3.6.3 エンコーダの入出力処理 {#363-encoder-input-and-output-process}

<!-- source: EN PDF p46; unit 337 -->

現在、エンコーダのデフォルトの入力インターフェイスはブロッキング呼び出しのみをサポートし、出力インターフェイスはノンブロッキング呼び出しとブロッキング呼び出しをサポートします。デフォルトはノンブロッキング呼び出しです。データの取得に失敗する可能性があります。使用する際には注意が必要です。

<!-- source: EN PDF p46; unit 338 -->

#### 3.6.4 プラグインのカスタム レート制御戦略メカニズム {#364-plug-in-custom-rate-control-strategy-mechanism}

<!-- source: EN PDF p46; unit 339 -->

MPPは、独自の速度制御戦略を定義するためにユーザーをサポートしています。 レート制御戦略インターフェイスRcImplApiは、指定されたリンクでユーザー定義の処理方法をインサートするために使用されるエンコーディング処理フローにいくつかのホック関数を定義します。 特定の使用法については、デフォルトのH.264 / Hを参照してください。 265コード制御戦略実装(default_h264e / default_h265e構造)。

<!-- source: EN PDF p46; unit 340 -->

コード制御プラグイン メカニズムは MPP で予約されており、インターフェイスとプロセスは安定していません。今後も多くの調整が行われることが予想されます。コードを読んで理解し、このメカニズムの保守と更新を継続できるユーザーにのみ推奨されます。一般の方のご利用は推奨しておりません。

<!-- source: EN PDF p46; unit 341 -->

## 4 円 MPPのデモの記述 {#4-mpp-demo-description}

<!-- source: EN PDF p46; unit 342 -->

MPPのデモプログラムは目まぐるしく変化します。以下の説明は参考用です。実際の運用結果は実務に従うものとします。デモの動作環境は Android 32 ビット プラットフォームに基づいています。

<!-- source: EN PDF p46; unit 343 -->

### 4.1 デコーダのデモ {#41-decoder-demo}

<!-- source: EN PDF p46; unit 344 -->

デコダーデモは、decode_put_packetとdecode_get_frameインタフェース、マルチスレッドmpi_dec_mt_test、マルチインスタンスmpi_dec_multi_testを使用して、単一スレッドmpi_dec_testを含むmpi_dec_testシリーズプログラムです。

<!-- source: EN PDF p46; unit 345 -->

以下は、Androidプラットフォームでmpi_dec_testを例として使用している例です。 まず、mpi_dec_testを直接実行し、以下のようにログにヘルプ文書を印刷することができます。

<!-- source: EN PDF p47; unit 346 -->

![オリジナルテクニカルフィギュア、英語PDFページ 47](/docs/rockchip-mpp/assets/en-p047-figure-01.webp)

Figure コード/ログのコピー可能な転写 (ソース テキストは保持されます。実行可能であることを主張するものではありません):

```text
--------- beginning of main
08-16 05:00:51.320  2150  2150 I mpi_dec_utils: usage: mpi_dec_test [options]
08-16 05:00:51.321  2150  2150 I mpi_dec_utils: -i    input_file   input bitstream file
08-16 05:00:51.321  2150  2150 I mpi_dec_utils: -o    output_file  output decoded frame file
08-16 05:00:51.321  2150  2150 I mpi_dec_utils: -w    width        the width of input bitstream
08-16 05:00:51.321  2150  2150 I mpi_dec_utils: -h    height       the height of input bitstream
08-16 05:00:51.321  2150  2150 I mpi_dec_utils: -t    type         input stream coding type
08-16 05:00:51.321  2150  2150 I mpi_dec_utils: -f    format       output frame format type
08-16 05:00:51.321  2150  2150 I mpi_dec_utils: -n    frame_number max output frame number
08-16 05:00:51.321  2150  2150 I mpi_dec_utils: -s    instance_nb  number of instances
08-16 05:00:51.321  2150  2150 I mpi_dec_utils: -v    trace option q - quiet f - show fps
08-16 05:00:51.321  2150  2150 I mpi_dec_utils: -slt  slt file     slt verify data file
08-16 05:00:51.321  2150  2150 I mpi_dec_utils: -help help         show help
08-16 05:00:51.321  2150  2150 I mpi      : mpp coding type support list:
08-16 05:00:51.321  2150  2150 I mpi      : type: dec id 0 coding: mpeg2         id 2
08-16 05:00:51.321  2150  2150 I mpi      : type: dec id 0 coding: mpeg4         id 4
08-16 05:00:51.321  2150  2150 I mpi      : type: dec id 0 coding: h.263         id 3
08-16 05:00:51.321  2150  2150 I mpi      : type: dec id 0 coding: h.264/AVC     id 7
08-16 05:00:51.321  2150  2150 I mpi      : type: dec id 0 coding: h.265/HEVC    id 16777220
08-16 05:00:51.321  2150  2150 I mpi      : type: dec id 0 coding: vp8           id 9
08-16 05:00:51.321  2150  2150 I mpi      : type: dec id 0 coding: VP9           id 10
08-16 05:00:51.321  2150  2150 I mpi      : type: dec id 0 coding: avs+          id 16777221
08-16 05:00:51.321  2150  2150 I mpi      : type: dec id 0 coding: avs2          id 16777223
08-16 05:00:51.321  2150  2150 I mpi      : type: dec id 0 coding: jpeg          id 8
08-16 05:00:51.321  2150  2150 I mpi      : type: dec id 0 coding: av1           id 16777224
08-16 05:00:51.321  2150  2150 I mpi      : type: enc id 1 coding: h.264/AVC     id 7
08-16 05:00:51.322  2150  2150 I mpi      : type: enc id 1 coding: jpeg          id 8
08-16 05:00:51.322  2150  2150 I mpi      : type: enc id 1 coding: h265          id 16777220
08-16 05:00:51.322  2150  2150 I mpi      : type: enc id 1 coding: vp8           id 9
```

<!-- source: EN PDF p47; unit 347 -->

助け文書は、mpi_dec_testのコマンドパラメータの説明と、入力ビットストリームファイルのサポートされているコーディングタイプの記述の2つの部分に分けることができます。

<!-- source: EN PDF p47; unit 348 -->

コマンドパラメータの説明は以下の通りです。

<!-- source: EN PDF p47; unit 349 -->

| コマンドパラメータ | 説明 |
| --- | --- |
| -i | 入力ビットストリームファイル |
| -o | デコードされたフレーム ファイルを出力する |
| -w | 入力ビットストリームの幅 (ピクセル単位) |
| -h | 入力ビットストリームの高さ (ピクセル単位) |
| -t | 入力ビットストリーム符号化タイプ |
| -f | 出力フレームのフォーマットのタイプ、デフォルトによるNV12 |
| -n | 出力フレーム数の最大値。 入力ビットストリームが長すぎると、最初のnフレームのみをデコードできます。 |
| -s | インスタンスの数、デフォルトでは 1 |
| -v | トレース オプション: q - 静かです。 f - fpsを表示 |
| -slt | 出力デコードされたフレームに対応する slt 検証データ ファイル |
| -助けて | ヘルプを表示 |

<!-- source: EN PDF p48; unit 350 -->

mpi_dec_testのコマンドパラメータでは、入力ファイル(i)、コード型(t)は必須パラメーターです。出力ファイル(o)、画像幅(w)、デコードされたフレーム数(n)などのその他のパラメータは、より少ない効果を持つオプションのパラメータです。

<!-- source: EN PDF p48; unit 351 -->

mpi_dec_testのコマンドパラメータでは、sltはデータファイルが出力されたフレームデータを対応するサイクティック冗長チェックコードに変換します(utils/utils.cを参照してください)。 sltファイルのサイズは、多くの場合、わずか数のkBです。 チップのsltテストでは、出力フレームファイルの比較は、sltファイルと比較して変換され、テストサイクルを大幅に短縮できます。

<!-- source: EN PDF p48; unit 352 -->

以下のプリントは、MPPライブラリがサポートされているエンコーディングフォーマットを示しています。 MPEG2/4、H.263/4/5、VP8/9デコードをサポートしています。 idの後の数値は、フォーマットに対応する -t 項目の後にパラメータ値です。 パラメーター値は、OMXの定義から派生しています。 HEVCとAVSのフォーマットパラメータ値は他のフォーマットパラメータ値とかなり異なりますので、注意を払う必要があります。

<!-- source: EN PDF p48; unit 353 -->

/data/ にある ocrean.h264 の 30 フレームを例として、デモと出力を紹介します。コマンドは次のとおりです。

<!-- source: EN PDF p48; unit 354 -->

```text
mpi_dec_test -t 7 -i /data/ocrean.h264 -n 30
```

<!-- source: EN PDF p48; unit 355 -->

ここで、-t 7 は H.264 コード ストリームを示し、-i は入力ファイルを示し、-n 30 は 30 フレームのデコードを示します。すべてが正常であれば、次の結果が得られます。

<!-- source: EN PDF p48; unit 356 -->

![オリジナルテクニカルフィギュア、英語PDFページ 48](/docs/rockchip-mpp/assets/en-p048-figure-01.webp)

Figure コード/ログのコピー可能な転写 (ソース テキストは保持されます。実行可能であることを主張するものではありません):

```text
08-17 11:58:03.511  2801  2801 I mpi_dec_utils: input file /data/ocrean.h264 size 38052414
08-17 11:58:03.512  2801  2801 I mpi_dec_utils: cmd parse result:
08-17 11:58:03.512  2801  2801 I mpi_dec_utils: input  file name: /data/ocrean.h264
08-17 11:58:03.512  2801  2801 I mpi_dec_utils: output file name:
08-17 11:58:03.512  2801  2801 I mpi_dec_utils: width      :    0
08-17 11:58:03.512  2801  2801 I mpi_dec_utils: height     :    0
08-17 11:58:03.512  2801  2801 I mpi_dec_utils: type       :    7
08-17 11:58:03.512  2801  2801 I mpi_dec_utils: max frames :   30
08-17 11:58:03.512  2801  2801 I mpi_dec_test: mpi_dec_test start
08-17 11:58:03.512  2801  2801 I mpp_info: mpp version: 6cc173d1 author: Ding Wei    2022-08-29 [hal_avsd]: Fix crash on avsd ref err path
08-17 11:58:03.512  2801  2801 I mpi_dec_test: 0xf1c40730 mpi_dec_test decoder test start w 0 h 0 type 7
08-17 11:58:03.538  2801  2805 I mpi_dec_test: 0xf1c40730 decode_get_frame get info changed found
08-17 11:58:03.538  2801  2805 I mpi_dec_test: 0xf1c40730 decoder require buffer w:h [1920:1088] stride [1920:1088] buf_size 4177920
08-17 11:58:03.538  2801  2805 I mpi_dec_test: 0xf1c40730 decode get frame 0
08-17 11:58:03.585  2801  2805 I mpi_dec_test: 0xf1c40730 decode get frame 1
08-17 11:58:03.585  2801  2805 I mpi_dec_test: 0xf1c40730 decode get frame 2
08-17 11:58:03.585  2801  2805 I mpi_dec_test: 0xf1c40730 decode get frame 3
08-17 11:58:03.585  2801  2805 I mpi_dec_test: 0xf1c40730 decode get frame 4
08-17 11:58:03.586  2801  2805 I mpi_dec_test: 0xf1c40730 decode get frame 5
08-17 11:58:03.601  2801  2805 I mpi_dec_test: 0xf1c40730 decode get frame 6
08-17 11:58:03.608  2801  2805 I mpi_dec_test: 0xf1c40730 decode get frame 7
08-17 11:58:03.616  2801  2805 I mpi_dec_test: 0xf1c40730 decode get frame 8
08-17 11:58:03.624  2801  2805 I mpi_dec_test: 0xf1c40730 decode get frame 9
08-17 11:58:03.640  2801  2805 I mpi_dec_test: 0xf1c40730 decode get frame 10
08-17 11:58:03.647  2801  2805 I mpi_dec_test: 0xf1c40730 decode get frame 11
08-17 11:58:03.655  2801  2805 I mpi_dec_test: 0xf1c40730 decode get frame 12
08-17 11:58:03.664  2801  2805 I mpi_dec_test: 0xf1c40730 decode get frame 13
08-17 11:58:03.673  2801  2805 I mpi_dec_test: 0xf1c40730 decode get frame 14
08-17 11:58:03.681  2801  2805 I mpi_dec_test: 0xf1c40730 decode get frame 15
08-17 11:58:03.689  2801  2805 I mpi_dec_test: 0xf1c40730 decode get frame 16
08-17 11:58:03.698  2801  2805 I mpi_dec_test: 0xf1c40730 decode get frame 17
08-17 11:58:03.698  2801  2805 I mpi_dec_test: 0xf1c40730 decode get frame 18
08-17 11:58:03.706  2801  2805 I mpi_dec_test: 0xf1c40730 decode get frame 19
08-17 11:58:03.713  2801  2805 I mpi_dec_test: 0xf1c40730 decode get frame 20
08-17 11:58:03.726  2801  2805 I mpi_dec_test: 0xf1c40730 decode get frame 21
08-17 11:58:03.726  2801  2805 I mpi_dec_test: 0xf1c40730 decode get frame 22
08-17 11:58:03.734  2801  2805 I mpi_dec_test: 0xf1c40730 decode get frame 23
08-17 11:58:03.742  2801  2805 I mpi_dec_test: 0xf1c40730 decode get frame 24
08-17 11:58:03.749  2801  2805 I mpi_dec_test: 0xf1c40730 decode get frame 25
08-17 11:58:03.756  2801  2805 I mpi_dec_test: 0xf1c40730 decode get frame 26
08-17 11:58:03.764  2801  2805 I mpi_dec_test: 0xf1c40730 decode get frame 27
08-17 11:58:03.771  2801  2805 I mpi_dec_test: 0xf1c40730 decode get frame 28
08-17 11:58:03.778  2801  2805 I mpi_dec_test: 0xf1c40730 decode get frame 29
08-17 11:58:03.778  2801  2801 I mpi_dec_test: decode 30 frames time 263 ms delay 69 ms fps 113.99
08-17 11:58:03.781  2801  2801 I mpi_dec_test: test success max memory 19.92 MB
```

<!-- source: EN PDF p48; unit 357 -->

出力される情報には、MPP ライブラリのバージョン情報が含まれています。

<!-- source: EN PDF p48; unit 358 -->

```text
I mpp_info: mpp version: 6cc173d1 author: Ding Wei 2022-08-29 [hal_avsd]: Fix crash on avsd
ref err path
```

<!-- source: EN PDF p49; unit 359 -->

```text
I mpi_dec_test: 0xeebc01c0 decode_get_frame get info changed found
```

<!-- source: EN PDF p49; unit 360 -->

mpi_dec_testの印刷はMPPのデコーダーが情報変更のでき事を報告したことを示します。

<!-- source: EN PDF p49; unit 361 -->

```text
I mpi_dec_test: 0xeebc01c0 decoder require buffer w:h [1920:1080] stride [1920:1088]
buf_size 4177920
```

<!-- source: EN PDF p49; unit 362 -->

mpi_dec_testの印刷はMPPのデコーダーによって要求されるイメージ記憶状態を示します。

<!-- source: EN PDF p49; unit 363 -->

```text
I mpi_dec_test: 0xf1c40730 decode get frame 0
```

<!-- source: EN PDF p49; unit 364 -->

mpi_dec_testの印刷はデコーダーが普通イメージを解読し、出力することを示します。

<!-- source: EN PDF p49; unit 365 -->

```text
I mpi_dec_test: decode 30 frames time 263ms delay 69ms fps 113.99
```

<!-- source: EN PDF p49; unit 366 -->

mpi_dec_testの印刷はデコーダーが30フレームを解読するのに263msを使用することを示します、最初のフレームは69ms、fpsです113.99を遅らせます。

<!-- source: EN PDF p49; unit 367 -->

```text
I mpi_dec_test: test success max memory 19.92 MB
```

<!-- source: EN PDF p49; unit 368 -->

mpi_dec_testの印刷は解読の最高の記憶が19.92 MBであることを示します。

<!-- source: EN PDF p49; unit 369 -->

詳細なデコーダ デモ ソース コードについては、test/mpi_dec_test.c を参照してください。

<!-- source: EN PDF p49; unit 370 -->

### 4.2 エンコーダのデモ {#42-encoder-demo}

<!-- source: EN PDF p49; unit 371 -->

エンコーダデモは、mpi_enc_testシリーズプログラムで、シングルスレッドmpi_enc_testとマルチインスタンスmpi_enc_multi_testを含む。

<!-- source: EN PDF p49; unit 372 -->

たとえば、Androidプラットフォームでmpi_enc_testを取り出します。まず、mpi_enc_testを直接実行し、出力は次のようになります。

<!-- source: EN PDF p50; unit 373 -->

![オリジナルテクニカルフィギュア、英語PDFページ 50](/docs/rockchip-mpp/assets/en-p050-figure-01.webp)

Figure コード/ログのコピー可能な転写 (ソース テキストは保持されます。実行可能であることを主張するものではありません):

```text
08-16 10:41:16.339  2526  2526 I mpi_enc_utils: usage: mpi_enc_test [options]
08-16 10:41:16.339  2526  2526 I mpi_enc_utils: -i       input_file    input frame file
08-16 10:41:16.339  2526  2526 I mpi_enc_utils: -o       output_file   output encoded bitstream file
08-16 10:41:16.339  2526  2526 I mpi_enc_utils: -w       width         the width of input picture
08-16 10:41:16.339  2526  2526 I mpi_enc_utils: -h       height        the height of input picture
08-16 10:41:16.339  2526  2526 I mpi_enc_utils: -hstride hor_stride    the horizontal stride of input picture
08-16 10:41:16.339  2526  2526 I mpi_enc_utils: -vstride ver_stride    the vertical stride of input picture
08-16 10:41:16.339  2526  2526 I mpi_enc_utils: -f       format        the format of input picture
08-16 10:41:16.339  2526  2526 I mpi_enc_utils: -t       type          output stream coding type
08-16 10:41:16.339  2526  2526 I mpi_enc_utils: -tsrc    source type   input file source coding type
08-16 10:41:16.339  2526  2526 I mpi_enc_utils: -n       max frame number max encoding frame number
08-16 10:41:16.339  2526  2526 I mpi_enc_utils: -g       gop reference mode gop_mode:gop_len:vi_len
08-16 10:41:16.339  2526  2526 I mpi_enc_utils: -rc      rate control mode set rc_mode
08-16 10:41:16.339  2526  2526 I mpi_enc_utils: -bps     bps target:min:max set target/min/max bps and rc_mode
08-16 10:41:16.339  2526  2526 I mpi_enc_utils: -fps     in/output fps set input and output frame rate
08-16 10:41:16.339  2526  2526 I mpi_enc_utils: -q       quality control set qp_init/min/max/min_i/max_i
08-16 10:41:16.339  2526  2526 I mpi_enc_utils: -s       instance_nb   number of instances
08-16 10:41:16.339  2526  2526 I mpi_enc_utils: -v       trace option  q - quiet f - show fps
08-16 10:41:16.339  2526  2526 I mpi_enc_utils: -l       loop count    looping times for each frame
08-16 10:41:16.339  2526  2526 I mpi_enc_utils: -ini     ini file      encoder extra ini config file
08-16 10:41:16.339  2526  2526 I mpi_enc_utils: -slt     slt file      slt verify data file
08-16 10:41:16.339  2526  2526 I mpi      : mpp coding type support list:
08-16 10:41:16.339  2526  2526 I mpi      : type: dec id 0 coding: mpeg2         id 2
08-16 10:41:16.340  2526  2526 I mpi      : type: dec id 0 coding: mpeg4         id 4
08-16 10:41:16.340  2526  2526 I mpi      : type: dec id 0 coding: h.263         id 3
08-16 10:41:16.340  2526  2526 I mpi      : type: dec id 0 coding: h.264/AVC     id 7
08-16 10:41:16.340  2526  2526 I mpi      : type: dec id 0 coding: h.265/HEVC    id 16777220
08-16 10:41:16.340  2526  2526 I mpi      : type: dec id 0 coding: vp8           id 9
08-16 10:41:16.340  2526  2526 I mpi      : type: dec id 0 coding: VP9           id 10
08-16 10:41:16.340  2526  2526 I mpi      : type: dec id 0 coding: avs+          id 16777221
08-16 10:41:16.340  2526  2526 I mpi      : type: dec id 0 coding: avs2          id 16777223
08-16 10:41:16.340  2526  2526 I mpi      : type: dec id 0 coding: jpeg          id 8
08-16 10:41:16.340  2526  2526 I mpi      : type: dec id 0 coding: av1           id 16777224
08-16 10:41:16.340  2526  2526 I mpi      : type: enc id 1 coding: h.264/AVC     id 7
08-16 10:41:16.340  2526  2526 I mpi      : type: enc id 1 coding: jpeg          id 8
08-16 10:41:16.340  2526  2526 I mpi      : type: enc id 1 coding: h265          id 16777220
08-16 10:41:16.340  2526  2526 I mpi      : type: enc id 1 coding: vp8           id 9
08-16 10:41:16.340  2526  2526 I mpi      : mpp color support list:
08-16 10:41:16.340  2526  2526 I mpi      : color: id 0     0x00000 YUV420SP,         NV12
08-16 10:41:16.340  2526  2526 I mpi      : color: id 1     0x00001 YUV420SP-10bit
08-16 10:41:16.340  2526  2526 I mpi      : color: id 2     0x00002 YUV422SP,         NV24
08-16 10:41:16.340  2526  2526 I mpi      : color: id 3     0x00003 YUV422SP-10bit
08-16 10:41:16.340  2526  2526 I mpi      : color: id 4     0x00004 YUV420P,          I420
08-16 10:41:16.340  2526  2526 I mpi      : color: id 5     0x00005 YUV420SP,         NV21
08-16 10:41:16.340  2526  2526 I mpi      : color: id 6     0x00006 YUV422P,          422P
08-16 10:41:16.340  2526  2526 I mpi      : color: id 7     0x00007 YUV422SP,         NV42
08-16 10:41:16.340  2526  2526 I mpi      : color: id 8     0x00008 YUV422-YUYV,      YUY2
08-16 10:41:16.340  2526  2526 I mpi      : color: id 10    0x0000a YUV422-UYVY,      UYVY
08-16 10:41:16.340  2526  2526 I mpi      : color: id 12    0x0000c YUV400-Y8,        Y800
08-16 10:41:16.340  2526  2526 I mpi      : color: id 15    0x0000f YUV444SP
08-16 10:41:16.340  2526  2526 I mpi      : color: id 16    0x00010 YUV444P
08-16 10:41:16.340  2526  2526 I mpi      : color: id 65536 0x10000 RGB565
08-16 10:41:16.340  2526  2526 I mpi      : color: id 65537 0x10001 BGR565
08-16 10:41:16.340  2526  2526 I mpi      : color: id 65538 0x10002 RGB555
08-16 10:41:16.340  2526  2526 I mpi      : color: id 65539 0x10003 BGR555
08-16 10:41:16.340  2526  2526 I mpi      : color: id 65542 0x10006 RGB888
08-16 10:41:16.340  2526  2526 I mpi      : color: id 65543 0x10007 BGR888
08-16 10:41:16.340  2526  2526 I mpi      : color: id 65546 0x1000a ARGB8888
08-16 10:41:16.340  2526  2526 I mpi      : color: id 65547 0x1000b ABGR8888
08-16 10:41:16.340  2526  2526 I mpi      : color: id 65548 0x1000c BGRA8888
08-16 10:41:16.340  2526  2526 I mpi      : color: id 65549 0x1000d RGBA8888
```

<!-- source: EN PDF p50; unit 374 -->

ヘルプ ドキュメントは 3 つの部分に分かれています。

<!-- source: EN PDF p50; unit 375 -->

(1) mpi_enc_test のコマンド パラメータ記述;

<!-- source: EN PDF p50; unit 376 -->

(2) 出力符号化ビットストリーム ファイルの符号化タイプの説明。

<!-- source: EN PDF p50; unit 377 -->

(3) 入力画像のフォーマット記述。

<!-- source: EN PDF p50; unit 378 -->

コマンドパラメータの説明は以下の通りです。

<!-- source: EN PDF p51; unit 379 -->

| コマンドパラメータ | 説明 |
| --- | --- |
| -i | 入力フレームファイル |
| -o | エンコードされたビットストリームを出力する |
| -w | 入力ビットストリームの幅 (ピクセル単位) |
| -h | 入力ビットストリームの高さ (ピクセル単位) |
| -hstride | 入力画像の水平ストライド (バイト単位) |
| -vstride | 入力画像の垂直方向のストライド (1) |
| -f | 入力画像の形式、デフォルトでNV12 |
| -t | 出力ストリームのコーディングタイプ |
| ツイート | 入力ファイルソースのコーディングタイプ、コーデック性能テストでのみ使用(mpi_rc2_test.c参照) |
| -n | 最大のエンコーディングフレーム番号。 入力ビットストリームが長すぎると、最初のnフレームのみをデコードできます。 |
| -g | gopリファレンスモード |
| -rc | 設定 rc_mode、0:vbr 1:cbr 2:fixqp 3:avbr |
| -bps | ビットレートを設定する |
| ツイート | デフォルトで入力と出力フレームレート、30を設定します。 このコマンドパラメータは、入力フレームレートと出力フレームレートの比例した関係のみを記述します。これは実際のフレームレートに関連しています。 |
| -qc | 品質管理を設定する |
| -s | インスタンスの数、デフォルトでは 1 |
| -v | トレース オプション: q - 静かです。 f - fpsを表示 |
| -ini | エンコーダーの追加の ini 設定ファイル (まだ有効ではありません) |
| -slt | 出力エンコードされたビットストリームに対応する slt 検証データ ファイル |

<!-- source: EN PDF p51; unit 380 -->

mpi_enc_test コマンドパラメータ、画像幅(w)、画像高さ(h)、およびコーディングタイプ(t)は必須設定パラメータであり、入力ファイル(i)、出力ファイル(o)、エンコードフレーム数(n)、入力画像の形式(f)など、他のパラメータは必須です。入力ファイルが指定されていない場合は、mpi_enc_test はエンコーディング用のデフォルトのカラーバーイメージを生成します。

<!-- source: EN PDF p51; unit 381 -->

mpi_enc_test コマンドパラメータは、ビットレート制御モードとビットレート制約パラメーターを介して出力ストリームのビットレートを制御することを可能にします。ビットレートコントロールモードは、可変ビットレートモード(VBR)、固定ビットレートモード(CBR)、QP-調整ビットレートモード(FIXQP)、および適応ビットレートモード(AVBR)に分割され、デフォルトモードは VBR です。ビットレート制約パラメータは、MPP 内の参照速度を提供します。

<!-- source: EN PDF p52; unit 382 -->

mpi_enc_test コマンドパラメータの入力/出力フレームレート制御(fps)の形式は次のとおりです。

<!-- source: EN PDF p52; unit 383 -->

```text
-fps fps_in_num:fps_in_den:fps_in_flex/fps_out_num:fps_out_den:fps_out_flex
```

<!-- source: EN PDF p52; unit 384 -->

ここで、in/out は入力/出力を表し、num は分子を表し、den は分母を表します。flex は 0 が固定フレーム レートを示し、1 が可変フレーム レートを示します。入力と出力のデフォルトの num と den はそれぞれ 30 と 1 で、デフォルトの入力/出力フレーム レートが 30 であることを示します。このコマンド パラメータは入力フレーム レートと出力フレーム レートの比例関係のみを示し、実際のフレーム レートには依存しません。

<!-- source: EN PDF p52; unit 385 -->

mpi_enc_test コマンドパラメータでは、出力ストリーム形式が H.264、H.265、VP8、またはJPEG の場合のみ、品質管理が有効になります。 コマンド形式は次のとおりです。

<!-- source: EN PDF p52; unit 386 -->

```text
-qc qp_init/min/max/min_i/max_i
```

<!-- source: EN PDF p52; unit 387 -->

ここで、qp は品質パラメータを表し、init は初期値を表し、min は最小値を表し、max は最大値を表します。接尾辞 i は、指定されていない場合は I フレームの最大値を示し、B フレームと P フレームを表します。

<!-- source: EN PDF p52; unit 388 -->

mpi_enc_test コマンドパラメータでは、ロギングオプション(v)が q に設定されている場合、毎日ログが無効になります。f に設定すると、平均フレームレートと現在のフレームレートが毎秒一度印刷されます。

<!-- source: EN PDF p52; unit 389 -->

画像の色空間形式は YUV と RGB に分けられます。 MPP は、異なるレイアウトに対応する異なるパラメータ値を持つ複数のフォーマット (f) をサポートします。 YUV 形式と RGB 形式のパラメータ値の間には大きな違いがあることに注意してください。

<!-- source: EN PDF p52; unit 390 -->

30 フレームを含むディレクトリ /data にある ocrean.yuv のエンコードを例として、対応するデモと出力を説明します。実行中のコマンドは次のとおりです。

<!-- source: EN PDF p52; unit 391 -->

```text
mpi_enc_test -w 1920 -h 1080 -t 7 -i /data/ocrean.yuv -o /data/out.h264 -n 30
```

<!-- source: EN PDF p52; unit 392 -->

すべてが正常であれば、次の結果が得られます。

<!-- source: EN PDF p53; unit 393 -->

![オリジナルテクニカルフィギュア、英語PDFページ 53](/docs/rockchip-mpp/assets/en-p053-figure-01.webp)

Figure コード/ログのコピー可能な転写 (ソース テキストは保持されます。実行可能であることを主張するものではありません):

```text
08-17 11:54:12.841  2790  2790 I mpi_enc_utils: cmd parse result:
08-17 11:54:12.841  2790  2790 I mpi_enc_utils: input  file name: /data/ocrean.yuv
08-17 11:54:12.841  2790  2790 I mpi_enc_utils: output file name: /data/out.h264
08-17 11:54:12.841  2790  2790 I mpi_enc_utils: width     : 1920
08-17 11:54:12.841  2790  2790 I mpi_enc_utils: height    : 1080
08-17 11:54:12.841  2790  2790 I mpi_enc_utils: format    :    0
08-17 11:54:12.841  2790  2790 I mpi_enc_utils: type      :    7
08-17 11:54:12.842  2790  2791 I mpi_enc_test: mpi_enc_test start
08-17 11:54:12.844  2790  2791 I mpp_info: mpp version: 6cc173d1 author: Ding Wei    2022-08-29 [hal_avsd]: Fix crash on avsd ref err path
08-17 11:54:12.844  2790  2791 I mpi_enc_test: 0xe9a806d0 encoder test start w 1920 h 1080 type 7
08-17 11:54:12.846  2790  2792 I mpp_enc : MPP_ENC_SET_RC_CFG bps 7776000 [486000 : 8262000] fps [30:30] gop 60
08-17 11:54:12.846  2790  2792 I h264e_api_v2: MPP_ENC_SET_PREP_CFG w:h [1920:1080] stride [1920:1080]
08-17 11:54:12.846  2790  2792 I mpp_enc : send header for set cfg change input/format/color
08-17 11:54:12.846  2790  2792 I mpp_enc : mode vbr bps [486000:7776000:8262000] fps fix [30/1] -> fix [30/1] gop i [60] v [0]
08-17 11:54:12.867  2790  2791 I mpi_enc_test: chn 0 encoded frame 0  size 218616 qp 11
08-17 11:54:12.878  2790  2791 I mpi_enc_test: chn 0 encoded frame 1  size 53379  qp 16
08-17 11:54:12.889  2790  2791 I mpi_enc_test: chn 0 encoded frame 2  size 44736  qp 18
08-17 11:54:12.899  2790  2791 I mpi_enc_test: chn 0 encoded frame 3  size 46086  qp 19
08-17 11:54:12.910  2790  2791 I mpi_enc_test: chn 0 encoded frame 4  size 49246  qp 19
08-17 11:54:12.921  2790  2791 I mpi_enc_test: chn 0 encoded frame 5  size 44351  qp 21
08-17 11:54:12.932  2790  2791 I mpi_enc_test: chn 0 encoded frame 6  size 45968  qp 21
08-17 11:54:12.945  2790  2791 I mpi_enc_test: chn 0 encoded frame 7  size 39819  qp 22
08-17 11:54:12.956  2790  2791 I mpi_enc_test: chn 0 encoded frame 8  size 40786  qp 22
08-17 11:54:12.968  2790  2791 I mpi_enc_test: chn 0 encoded frame 9  size 29039  qp 22
08-17 11:54:12.993  2790  2791 I mpi_enc_test: chn 0 encoded frame 10 size 30438  qp 23
08-17 11:54:13.017  2790  2791 I mpi_enc_test: chn 0 encoded frame 11 size 38220  qp 23
08-17 11:54:13.042  2790  2791 I mpi_enc_test: chn 0 encoded frame 12 size 35324  qp 24
08-17 11:54:13.068  2790  2791 I mpi_enc_test: chn 0 encoded frame 13 size 36299  qp 24
08-17 11:54:13.093  2790  2791 I mpi_enc_test: chn 0 encoded frame 14 size 36672  qp 24
08-17 11:54:13.120  2790  2791 I mpi_enc_test: chn 0 encoded frame 15 size 36288  qp 25
08-17 11:54:13.147  2790  2791 I mpi_enc_test: chn 0 encoded frame 16 size 30886  qp 26
08-17 11:54:13.173  2790  2791 I mpi_enc_test: chn 0 encoded frame 17 size 31390  qp 25
08-17 11:54:13.199  2790  2791 I mpi_enc_test: chn 0 encoded frame 18 size 32035  qp 26
08-17 11:54:13.223  2790  2791 I mpi_enc_test: chn 0 encoded frame 19 size 30808  qp 26
08-17 11:54:13.248  2790  2791 I mpi_enc_test: chn 0 encoded frame 20 size 32234  qp 26
08-17 11:54:13.272  2790  2791 I mpi_enc_test: chn 0 encoded frame 21 size 31154  qp 26
08-17 11:54:13.297  2790  2791 I mpi_enc_test: chn 0 encoded frame 22 size 30745  qp 26
08-17 11:54:13.323  2790  2791 I mpi_enc_test: chn 0 encoded frame 23 size 32082  qp 26
08-17 11:54:13.349  2790  2791 I mpi_enc_test: chn 0 encoded frame 24 size 31948  qp 26
08-17 11:54:13.374  2790  2791 I mpi_enc_test: chn 0 encoded frame 25 size 27847  qp 27
08-17 11:54:13.400  2790  2791 I mpi_enc_test: chn 0 encoded frame 26 size 31434  qp 27
08-17 11:54:13.427  2790  2791 I mpi_enc_test: chn 0 encoded frame 27 size 31533  qp 27
08-17 11:54:13.453  2790  2791 I mpi_enc_test: chn 0 encoded frame 28 size 31289  qp 27
08-17 11:54:13.478  2790  2791 I mpi_enc_test: chn 0 encoded frame 29 size 32659  qp 27
08-17 11:54:13.480  2790  2790 I mpi_enc_test: chn 0 encode 30 frames time 628 ms delay 4 ms fps 47.72 bps 10265048
08-17 11:54:13.481  2790  2790 I mpi_enc_test: mpi_enc_test average frame rate 47.72
```

<!-- source: EN PDF p53; unit 394 -->

デコーダーデモに関するログ紹介は省略しています。

<!-- source: EN PDF p53; unit 395 -->

```text
I mpp_enc: MPP_ENC_SET_RC_CFG bps 7776000 [486000:8262000] fps [30:30] gop 60
```

<!-- source: EN PDF p53; unit 396 -->

エンコーダのデフォルトのビットレート制御パラメータ。ターゲット ビットレートは 7.8 Mbps、下位基準ビットレートは 0.5 Mbps、上限基準ビットレートは 8.3 Mbps です。デフォルトの入力および出力フレーム レートは 30、デフォルトの GOP サイズは 60 です。

<!-- source: EN PDF p53; unit 397 -->

```text
I mpi_enc_test: chn 0 encoded frame 0 size 218616 qp 11
```

<!-- source: EN PDF p53; unit 398 -->

mpi_enc_testの印刷はエンコーダが普通符号化していることを示します。出力単フレームビットストリームのサイズは0.2 Mであり、品質パラメータは11です。

<!-- source: EN PDF p53; unit 399 -->

```text
I mpi_enc_test: chn 0 encode 30 frames time 628 ms delay 4 ms fps 47.72 bps 10265048
```

<!-- source: EN PDF p53; unit 400 -->

mpi_enc_test 印刷は、エンコーダが 628 ms 内の 30 フレームをエンコードし、最初のフレームの 4 ms の遅延で示します。 フレームレートは 47.72 fps であり、ビットレートは 10.2 Mbps です。

<!-- source: EN PDF p53; unit 401 -->

```text
I mpi_enc_test: mpi_enc_test average frame rate 47.72
```

<!-- source: EN PDF p53; unit 402 -->

mpi_enc_test 印刷は、エンコーダの平均フレームレートが 47.72 fps であることを示しています。

<!-- source: EN PDF p53; unit 403 -->

エンコーダの制御パラメータは、環境変数を通じて構成することもできます。 Android 環境で環境変数を構成するコマンドは次のとおりです。

<!-- source: EN PDF p54; unit 404 -->

```text
setprop <control parameter> value
```

<!-- source: EN PDF p54; unit 405 -->

Linux 環境で環境変数を構成するコマンドは次のとおりです。

<!-- source: EN PDF p54; unit 406 -->

```text
export <control parameter>=value
```

<!-- source: EN PDF p54; unit 407 -->

対応する説明は次のとおりです。

<!-- source: EN PDF p55; unit 408 -->

| 制御変数 | タイプ | 説明 |
| --- | --- | --- |
| constraint_set | RK_U32 | H.264ビットストリームのみ有効 constraint_set0_flag に へ へ へ constraint_set5_flag 構文で。 強制フラグ force_flag 強制制約パラメータ constraint_force フォーマットに格納されます。 &#124; 00 &#124; force_flag &#124; 00 &#124; constraint_force &#124; 最低6ビットのみ有効で、対応 constraint_set5_flag に へ へ へ constraint_set0_flag . . . いつか force_flag は1、対応する constraint_set エンコーダーに構成します。 |
| split_mode | RK_U32 | エンコーダの分裂モード。 0: 分割なし 1: スライスのサイズに従ってスライスを分裂させます。 2: マクロブロックやCTUの数に応じてスライスを分割します。 |
| split_arg | RK_U32 | split_argはエンコーダーsplit_modeが有効になった場合にのみ効果をとります。 バイト単位で、このパラメータは各スライスのバイト制限です。CTUでは、各スライスのCTU制限となります。 |
| split_out | RK_U32 | 出力モードを分割し、エンコーダの分割モードが有効になっている場合にのみ有効です。 1:低遅延出力モード; 2:セグメント情報出力モード。 低遅延出力モードでは、エンコーダは各スライスを低遅延で出力します。セグメント情報出力モードの下、エンコーダは各スライスのセグメント情報をカプセル化します。 |
| sei_mode | RK_U32 | SEI の書き込みモード。 0: SEI 書き込みなし; 1: シーケンス書き込みモード; 2: フレーム書き込みモード。 連続した書き込みモードでは、各GOPに対しては1つのSEIしかありません。フレーム書き込みモードの下のSEIは、各フレームの前にSEI情報が変更された場合も追加されます。 |
| gop_mode | RK_U32 | ゴップ参照モード。 環境変数 gop_mode が設定されていない場合、コマンドパラメータに従って構成されます。そうしないと環境変数に従って構成されます。 |
| osd_enable | RK_U32 | OSDパレットを有効にします。 |
| osd_mode | RK_U32 | OSDパレットモードは、OSDパレットを有効にした後にのみ有効です。 0: デフォルト設定; 1: ユーザー定義の設定。 |
| roi_enable | RK_U32 | ROIテストを有効にし、プラットフォームのデフォルトroi_type設定を使用します。 |
| roi_type | RK_U32 | roi_typeの強制構成。 |
| user_data_enable | RK_U32 | ユーザーデータを有効にします。 |

<!-- source: EN PDF p55; unit 409 -->

エンコーダ デモの具体的なコードは test/mpi_enc_test.c にありますが、現在のエンコーダ デモではエンキュー/デキュー インターフェイス モードが使用されており、これは後で変更されます。

<!-- source: EN PDF p56; unit 410 -->

### 4.3 ユーティリティ {#43-utilities}

<!-- source: EN PDF p56; unit 411 -->

MPP は、ハードウェア、ソフトウェア プラットフォーム、および MPP ライブラリ自体をテストできる単体テスト用のツール プログラムをいくつか提供します。

<!-- source: EN PDF p56; unit 412 -->

mpp_info_test

<!-- source: EN PDF p56; unit 413 -->

MPP ライブラリのバージョン情報を読み取って出力するために使用されます。問題をフィードバックする場合は、印刷された情報を添付できます。

<!-- source: EN PDF p56; unit 414 -->

mpp_buffer_test

<!-- source: EN PDF p56; unit 415 -->

カーネル メモリ アロケータが正常かどうかをテストするために使用されます。

<!-- source: EN PDF p56; unit 416 -->

mpp_mem_test

<!-- source: EN PDF p56; unit 417 -->

Cライブラリのメモリアロケータが正常かどうかをテストするために使用されます。

<!-- source: EN PDF p56; unit 418 -->

mpp_runtime_test

<!-- source: EN PDF p56; unit 419 -->

一部のハードウェアおよびソフトウェアの実行環境が正常かどうかをテストするために使用されます。

<!-- source: EN PDF p56; unit 420 -->

mpp_platform_test

<!-- source: EN PDF p56; unit 421 -->

チップのプラットフォーム情報を読み取り、正常かどうかをテストするために使用されます。

<!-- source: EN PDF p56; unit 422 -->

## 5 円 MPPライブラリコンパイルと使用 {#5-mpp-library-compiling-and-use}

<!-- source: EN PDF p56; unit 423 -->

### 5.1 ソースコードのダウンロード {#51-download-source-code}

<!-- source: EN PDF p56; unit 424 -->

MPP ソース コードは公式アドレス: https://github.com/rockchip-linux/mpp で公開されています。

<!-- source: EN PDF p56; unit 425 -->

リリース ブランチはリリース ブランチ、開発ブランチは開発ブランチ、デフォルトは開発ブランチです。

<!-- source: EN PDF p56; unit 426 -->

ダウンロードのコマンド: git clone https://github.com/rockchip-linux/mpp.git

<!-- source: EN PDF p56; unit 427 -->

### 5.2 コンパイル {#52-compiling}

<!-- source: EN PDF p56; unit 428 -->

MPP ソース コードのコンパイル スクリプトは cmake です。 2.8.12以降のバージョンに依存します。 3.x バージョンを使用することをお勧めします。 cmake-3.28 バージョン検証に合格しました。 cmake ツールの上位バージョンを使用すると、さらに多くの警告が生成される場合があります。

<!-- source: EN PDF p57; unit 429 -->

#### 5.2.1 Android プラットフォームのクロスコンパイル {#521-android-platform-cross-compiling}

<!-- source: EN PDF p57; unit 430 -->

Android ライブラリのコンパイルには ndk 環境が必要で、デフォルトのスクリプトは android-ndk-r16b を使用してコンパイルされます。 android-ndk-r16b と android-ndk-r25c の両方が検証されています。前者は Android 14 より前の SDK に適用され、後者は Android 14 より上の SDK に適用されます。

<!-- source: EN PDF p57; unit 431 -->

r16b ndk を例に挙げます。

<!-- source: EN PDF p57; unit 432 -->

r16b ndk のダウンロードパスは、ソースコードディレクトリにある build/android/ndk_links.md ファイルで見つけることができます。

<!-- source: EN PDF p57; unit 433 -->

ダウンロードしたndkを /home/pub/ndk/android-ndk-r16b に解凍するか、ビルド/アンドロイド/ディレクトリのenv_setup.shスクリプトのANDROID_NDK変数パスを手動で変更します。

<!-- source: EN PDF p57; unit 434 -->

build/android/arm/ ディレクトリに移動し、make-Android.bash スクリプトを実行してコンパイル用の Makefile を生成し、make –j16 を実行してコンパイルします。

<!-- source: EN PDF p57; unit 435 -->

#### 5.2.2 Unix/Linux プラットフォームのコンパイル {#522-unixlinux-platform-compiling}

<!-- source: EN PDF p57; unit 436 -->

まず build/linux/arm/ ディレクトリの arm.linux.cross.cmake ファイルでツールチェーンを構成し、次に make-Makefiles.bash スクリプトを実行して cmake 経由で Makefile を生成し、最後に make –j16 を実行してコンパイルします。

<!-- source: EN PDF p57; unit 437 -->

MPP は、開発ボード上で実行される Debian での直接コンパイルもサポートしています。

<!-- source: EN PDF p57; unit 438 -->

## 6 円 よくある質問 {#6-frequently-asked-questions}

<!-- source: EN PDF p57; unit 439 -->

Q: Aarch64 コンパイル エラー。エラーは `system_property_get` への未定義の参照です。

<!-- source: EN PDF p57; unit 440 -->

A: これは Google 64 ビット NDK の問題です。一部のシンボル定義が libc.so にありません。この問題については、以下を参照してください。

<!-- source: EN PDF p57; unit 441 -->

[http://stackoverflow.com/questions/28413530/api-to-get-android-system-properties-is-removed-in-arm64-platforms](http://stackoverflow.com/questions/28413530/api-to-get-android-system-properties-is-removed-in-arm64-platforms)

<!-- source: EN PDF p57; unit 442 -->

ソリューション: MPP は、対応する libc.so をビルド/アンドロイド/aarch64/fix/ ディレクトリに置き、ライブラリを path_to_ndk/platforms/android-21/arch-arm64/usr/lib/ パスにコピーします。 再コンパイルが必要です。

<!-- source: EN PDF p57; unit 443 -->

Q: 実行すると以下のカーネルログが出力されますが問題ありませんか?

<!-- source: EN PDF p57; unit 444 -->

vpu_service_ioctl:1844: エラー: unknow vpu サービス ioctl cmd 40086c01

<!-- source: EN PDF p57; unit 445 -->

A: 問題ありません。mpp はカーネル ドライバーに依存関係があり、カーネル ドライバーのインターフェイスのバージョンが異なるため、mpp は複数回試行します。失敗した場合は、別のインターフェイスが試行されます。この印刷は試行が失敗したときに印刷され、一度だけ印刷されます。この出力は無視して構いません。

<!-- source: EN PDF p57; unit 446 -->

Q: MPP の異常動作の問題をどのように分析すればよいですか?

<!-- source: EN PDF p57; unit 447 -->

A: まずエラー ログを分析します。カーネルデバイスのオープンに失敗したログがある場合は、カーネルプラットフォームのビデオコーデックのハードウェアデバイス設定ファイルが利用可能かどうかを分析し、問題をredmineに送信する必要があります。動作環境の問題を分析した後、MPP の動作内部の問題を分析します。

{% endraw %}
