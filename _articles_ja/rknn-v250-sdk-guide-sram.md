---
title: RKNN2 SDK V2.5.0・RK3588/RK3576 NPU SRAM
description: RKNN2 SDK V2.5.0・RK3588/RK3576 NPU SRAM・完全開発ガイドシリーズ
excerpt: RK3588/RK3576 NPUのスラム
translation_key: rknn-v250-sdk-guide-sram
slug: rknn-v250-sdk-guide-sram
lang: ja
date: '2026-10-29'
author: ArmSoM 編集部 · Rockchip 資料に基づく
category: ai
products: []
reference_products: []
tags:
- RKNN
- ツールキット2
- V2.5.0
- NPU
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

プラットフォーム参照:この記事は、ソースが示す SoCs、Linux/Android Runtime と Toolkit の組み合わせだけを含む、Rockchip RKNN2 SDK V2.5.0 開発ガイドに従います。 特長は、各セクションのチップ、SDK、ドライバー、カーネルの条件下で適用されます。すべてのArmSoMボードに自動的に適用されません。 実際のArmSoM BSP、NPUドライバ、ランタイム、モデルバージョンの展開前にご確認ください。 いいえArmSoMハードウェア検証が行われました。ログ、パフォーマンス図、サンプルはソースに属しています。

ソースと校正:中国語のV2.5.0(182ページ)に従う。英語、ロシア語、ドイツ語は英語V2.5.0(208ページ)に従います。 ソース固有の技術情報を保持します。 古いバージョンのコンテンツは、新しいバージョンの事実として提示されません。 中国語の図は中国語PDFから来ています。EN/RU/DE図は別々の抽出されたベクトルフローチャートを含む英語PDFから来ています。 元のセクションと式番号は残ります。 ソースのクロスリファレンスは、まだ古いチャプター番号を使用します。動的形状のキャパシティ例には、「1224+140=264」、TP_NORMサポートステートメントの競合、init()/rknn.val_perf()などの名前は、後のAPIの説明と異なる。 これらのソースの問題は、実行前に実際のV2.5.0 SDKヘッダー/API参照に対してチェックを要求します。 コードとパラメータは残ります。PDFのラッピングとテーブルの継続が修復されます。

[Rockchip RKNN2 SDK V2.5.0](https://github.com/airockchip/rknn-toolkit2/tree/master/doc)

RKNN2 SDK V2.5.0・15/22**

[1. ソフトウェアスタックと基本概念](/ja/articles/rknn-v250-sdk-guide-overview/)

[2. 環境、バージョン、ボード接続](/ja/articles/rknn-v250-sdk-guide-environment/)

[3. 開発フローとインターフェースの選択](/ja/articles/rknn-v250-sdk-guide-workflow/)

[4. モデル変換と ONNX の編集](/ja/articles/rknn-v250-sdk-guide-conversion/)

[5. 量子化、混合量子化、QAT](/ja/articles/rknn-v250-sdk-guide-quantization/)

[6. 推論、精度、性能、メモリの評価](/ja/articles/rknn-v250-sdk-guide-evaluation/)

[7. Runtime のライフサイクル、レイアウト、メモリ](/ja/articles/rknn-v250-sdk-guide-runtime-basics/)

[8. ゼロコピー API と入出力の制約](/ja/articles/rknn-v250-sdk-guide-zero-copy/)

[9. C API によるデプロイとコード生成](/ja/articles/rknn-v250-sdk-guide-c-deployment/)

[10. Toolkit Lite2 による Python デプロイ](/ja/articles/rknn-v250-sdk-guide-lite-deployment/)

[11. Matmul API と行列レイアウト](/ja/articles/rknn-v250-sdk-guide-matmul/)

[12. NPU のマルチコア設定と性能](/ja/articles/rknn-v250-sdk-guide-multicore/)

[13. 動的形状モデルとデプロイ](/ja/articles/rknn-v250-sdk-guide-dynamic-shape/)

[14. マルチバッチ推論](/ja/articles/rknn-v250-sdk-guide-multi-batch/)

RK3588/RK3576 NPU SRAM**の特長

[16. キャッシュコヒーレンシとスパース推論](/ja/articles/rknn-v250-sdk-guide-cache-sparsity/)

[17. カスタム演算子：Python と C API](/ja/articles/rknn-v250-sdk-guide-custom-operators/)

[18. 暗号化モデルのデプロイ](/ja/articles/rknn-v250-sdk-guide-encryption/)

[19. 精度の問題の切り分け](/ja/articles/rknn-v250-sdk-guide-accuracy/)

[20. 性能分析とネットワーク最適化](/ja/articles/rknn-v250-sdk-guide-performance/)

[21. メモリ分析、共有、再利用](/ja/articles/rknn-v250-sdk-guide-memory/)

[22. FAQ、エラー処理、参考資料](/ja/articles/rknn-v250-sdk-guide-faq/)

{% raw %}

### 4.1.5 RK3588/RK3576 NPUのSRAM {#415-rk3588rk3576-npu-sram}

RK3588 SOC には内部に SRAM 1MB が含まれており、そのうちの 956KB は SOC 上のさまざまな IP で使用できます。 RKNPU の指定割り当てをサポートします。

RK3576 SOC には内部に SRAM 512KB が含まれており、そのうちの 480KB は SOC 上のさまざまな IP で使用できます。 RKNPU の指定割り当てをサポートします。

SRAM は、RKNPU アプリケーションが DDR 帯域幅の圧力を軽減するのに役立ちますが、推論時間に一定の影響を与える可能性があります。

#### 4.1.5.1 RKNPUの環境の設備 {#4151-rknpu-environmental-requirements}

##### 4.1.5.1.1 カーネル環境要件 {#41511-kernel-environment-requirements}

RKNPU ドライバーのバージョン&gt;=0.8.0

カーネルの設定は、CONFIG_ROCKCHIP_RKNPU_SRAM=y を有効にする必要があります。

Android システム設定パスは次のとおりです。

```text
<path-to-your-kernel>/arch/arm64/configs/rockchip_defconfig
```

Linux システム構成パスは次のとおりです。

```text
<path-to-your-kernel>/arch/arm64/configs/rockchip_linux_defconfig
```

カーネルの対応する DTS は、システム SRAM から RKNPU に割り当てられる必要があります。

システムからRKNPUにSRAMの必要なサイズを割り当てます。 RK3588に割り当てることができる最大サイズは956KBであり、RK3576に割り当てることができる最大サイズは480KBであり、サイズは4K整列する必要があります。

注: SRAM は、コーデック モジュールなどのデフォルト システムの他の IP に割り当てられている場合があります。各 IP に割り当てられた SRAM 領域は重複できません。重複すると、同時読み取りと書き込みによってデータの混乱が発生します。

956KBをRK3588と480KBをRKNPU用RK3576に割り当てる例は次のとおりです。

RK3588:

```text
syssram: sram@ff001000 {
  compatible = "mmio-sram";
  reg = <0x0 0xff001000 0x0 0xef000>;

  #address-cells = <1>;
  #size-cells = <1>;
  ranges = <0x0 0x0 0xff001000 0xef000>;
  /* Allocate RKNPU SRAM /
  / start address and size should be 4k algin */
  rknpu_sram: rknpu_sram@0 {
    reg = <0x0 0xef000>; // 956KB
  };
};
```

割り当てられた SRAM を RKNPU ノードにマウントし、以下に示すように dtsi ファイルを変更します。

```text
<path-to-your-kernel>/arch/arm64/boot/dts/rockchip/rk3588s.dtsi
rknpu: npu@fdab0000 {
  compatible = "rockchip,rk3588-rknpu";
  /* ... /
  / Add reference RKNPU sram */
  rockchip,sram = <&rknpu_sram>;
  status = "disabled";
};
```

RK3576:

```text
sram: sram@3ff88000 {
  compatible = "mmio-sram";
  reg = <0x0 0x3ff88000 0x0 0x78000>;

  #address-cells = <1>;
  #size-cells = <1>;
  ranges = <0x0 0x0 0x3ff88000 0x78000>;
  /* Allocate RKNPU SRAM /
  / start address and size should be 4k algin */
  rknpu_sram: rknpu-sram@0 {
      reg = <0x0 0x78000>; // 480KB
  };
};
```

割り当てられた SRAM を RKNPU ノードにマウントし、以下に示すように dtsi ファイルを変更します。

```text
<path-to-your-kernel>/arch/arm64/boot/dts/rockchip/rk3576.dtsi
rknpu: npu@27700000 {
  compatible = "rockchip,rk3576-rknpu";
  /* ... /
  / Add reference RKNPU sram */
  rockchip,sram = <&rknpu_sram>;
  status = "disabled";
};
```

##### 4.1.5.1.2 RKNN SDK 版のお問い合わせ {#41512-rknn-sdk-version-requirments}

RKNPU ランタイム ライブラリ (librknnrt.so) バージョン &gt;=1.6.0

#### 4.1.5.2 利用料 {#4152-usage}

rknn_init() インターフェイスのフラグパラメータにRKNN_FLAG_ENABLE_SRAMを指定すると、このコンテキストでSRAMを有効にします。

たとえば:

```text
ret = rknn_init(&ctx, rknn_model, size, RKNN_FLAG_ENABLE_SRAM, NULL);
```

RKNN_FLAG_ENABLE_SRAMが設定されていると、モデルの内部のテンサーメモリとして、システムが利用できるSRAMから多くのメモリが割り当てられます。

注:

SRAMが特定のrknnコンテキストによって占有されると、他の rknn コンテキストは、このセグメントのSRAMを再利用するサポートは行いません。 rknn_api.h の RKNN_FLAG_SHARE_SRAM 機能はまだ実装されていません。

特定の rknn コンテキストがすべての SRAM を占有していない場合、残りの SRAM は他の rknn コンテキストで使用できます。

#### 4.1.5.3 デルブグ {#4153-debug}

##### 4.1.5.3.1 クエリSRAMを有効にします {#41531-query-sram-enable}

起動カーネルログでSRAMが有効になっているかをチェックします。これは、RKNPUで指定されたSRAMのアドレス範囲とサイズ情報を含むものを確認してください。

```text
rk3588_s:/ # dmesg | grep rknpu -i
RKNPU fdab0000.npu: RKNPU: sram region: [0x00000000ff001000, 0x00000000ff0f0000), sram size: 0xef000
```

##### 4.1.5.3.2 クエリSRAM使用 {#41532-query-sram-usage}

SRAM の使用状況はノードを通じて照会できます

以下は未使用の SRAM のビット チャートです。各点は 4K サイズを表します。

```text
rk3588_s:/ # cat /sys/kernel/debug/rknpu/mm
SRAM bitmap: "*" - used, "." - free (1bit = 4KB)
[000] [................................]
[001] [................................]
[002] [................................]
[003] [................................]
[004] [................................]
[005] [................................]
[006] [................................]
[007] [...............]
SRAM total size: 978944, used: 0, free: 978944
# Unit is Byte
```

以下は、512KB SRAM を使用した後のビットチャートです。

```text
rk3588_s:/ # cat /sys/kernel/debug/rknpu/mm
SRAM bitmap: "*" - used, "." - free (1bit = 4KB)
[000] [********************************]
[001] [********************************]
[002] [********************************]
[003] [********************************]
[004] [................................]
[005] [................................]
[006] [................................]
[007] [...............]
SRAM total size: 978944, used: 524288, free: 454656
# Unit is Byte
```

##### 4.1.5.3.3 RKNN API による SRAM サイズのクエリ {#41533-query-sram-size-through-rknn-api}

rknn_query()のRKNN_QUERY_MEM_SIZEインターフェイスによるSRAMサイズの情報をクエリする

```text
typedef struct _rknn_mem_size {
  uint32_t total_weight_size;
  uint32_t total_internal_size;
  uint64_t total_dma_allocated_size;
  uint32_t total_sram_size;
  uint32_t free_sram_size;
  uint32_t reserved[10];
} rknn_mem_size;
```

total_sram_size では、システムから RKNPU に割り当てられた SRAM の合計サイズを示します。単位は Byte です。

free_sram_sizeは残りのRKNPUによって使用できるSRAMのサイズを示します、単位はバイトです

##### 4.1.5.3.4 クエリモデル SRAM 稼働率 {#41534-query-model-sram-occupancy}

RKNPU デバイス環境では、RKNN アプリケーションを実行して SRAM 使用量の予測を出力する前に、次の環境変数を設定します。

```text
export RKNN_LOG_LEVEL=3
```

次のログに示されている、内部割り当て SRAM の層占有率:

```text
---------------------------------------------------------------------------
Total allocated Internal SRAM Size: 524288, Addr: [0xff3e0000, 0xff460000)
---------------------------------------------------------------------------
---------------------------------------------------------------------+---------
-------------------------+-----------
ID User Tensor DataType OrigShape NativeShape |
[Start End) Size | SramHit
---------------------------------------------------------------------+---------
-------------------------+-----------
1 ConvRelu input0 INT8 (1,3,224,224) (1,1,224,224,3) |
0xff3b0000 0xff3d4c00 0x00024c00 | \
2 ConvRelu output2 INT8 (1,32,112,112) (1,2,112,112,16) |
0xff404c00 0xff466c00 0x00062000 | 0x0005b400
3 ConvRelu output4 INT8 (1,32,112,112) (1,4,112,112,16) |
0xff466c00 0xff52ac00 0x000c4000 | 0x00000000
4 ConvRelu output6 INT8 (1,64,112,112) (1,4,112,112,16) |
0xff52ac00*0xff5eec00 0x000c4000 | 0x00000000
5 ConvRelu output8 INT8 (1,64,56,56) (1,4,56,56,16) |
0xff3e0000 0xff411000 0x00031000 | 0x00031000
6 ConvRelu output10 INT8 (1,128,56,56) (1,8,56,56,16) |
0xff411000 0xff473000 0x00062000 | 0x0004f000
7 ConvRelu output12 INT8 (1,128,56,56) (1,8,56,56,16) |
0xff473000 0xff4d5000 0x00062000 | 0x00000000
8 ConvRelu output14 INT8 (1,128,56,56) (1,8,56,56,16) |
0xff3e0000 0xff442000 0x00062000 | 0x00062000
9 ConvRelu output16 INT8 (1,128,28,28) (1,8,28,28,16) |
0xff442000 0xff45a800 0x00018800 | 0x00018800
10 ConvRelu output18 INT8 (1,256,28,28) (1,16,28,28,16) |
0xff3e0000 0xff411000 0x00031000 | 0x00031000
11 ConvRelu output20 INT8 (1,256,28,28) (1,16,28,28,16) |
0xff411000 0xff442000 0x00031000 | 0x00031000
12 ConvRelu output22 INT8 (1,256,28,28) (1,16,28,28,16) |
0xff3e0000 0xff411000 0x00031000 | 0x00031000
13 ConvRelu output24 INT8 (1,256,14,14) (1,16,14,14,16) |
0xff411000 0xff41d400 0x0000c400 | 0x0000c400
14 ConvRelu output26 INT8 (1,512,14,14) (1,32,14,14,16) |
0xff3e0000 0xff3f8800 0x00018800 | 0x00018800
15 ConvRelu output28 INT8 (1,512,14,14) (1,32,14,14,16) |
0xff3f8800 0xff411000 0x00018800 | 0x00018800
16 ConvRelu output30 INT8 (1,512,14,14) (1,32,14,14,16) |
0xff3e0000 0xff3f8800 0x00018800 | 0x00018800
17 ConvRelu output32 INT8 (1,512,14,14) (1,32,14,14,16) |
0xff3f8800 0xff411000 0x00018800 | 0x00018800
18 ConvRelu output34 INT8 (1,512,14,14) (1,32,14,14,16) |
0xff3e0000 0xff3f8800 0x00018800 | 0x00018800
19 ConvRelu output36 INT8 (1,512,14,14) (1,32,14,14,16) |
0xff3f8800 0xff411000 0x00018800 | 0x00018800
20 ConvRelu output38 INT8 (1,512,14,14) (1,32,14,14,16) |
0xff3e0000 0xff3f8800 0x00018800 | 0x00018800
21 ConvRelu output40 INT8 (1,512,14,14) (1,32,14,14,16) |
0xff3f8800 0xff411000 0x00018800 | 0x00018800
22 ConvRelu output42 INT8 (1,512,14,14) (1,32,14,14,16) |
0xff3e0000 0xff3f8800 0x00018800 | 0x00018800
23 ConvRelu output44 INT8 (1,512,14,14) (1,32,14,14,16) |
0xff3f8800 0xff411000 0x00018800 | 0x00018800
24 ConvRelu output46 INT8 (1,512,14,14) (1,32,14,14,16) |
0xff3e0000 0xff3f8800 0x00018800 | 0x00018800
25 ConvRelu output48 INT8 (1,512,7,7) (1,33,7,7,16) |
0xff3f8800 0xff3ff000 0x00006800 | 0x00006800
26 ConvRelu output50 INT8 (1,1024,7,7) (1,67,7,7,16) |
0xff3e0000 0xff3ed000 0x0000d000 | 0x0000d000
27 ConvRelu output52 INT8 (1,1024,7,7) (1,67,7,7,16) |
0xff3ed000 0xff3fa000 0x0000d000 | 0x0000d000
28 AveragePool output54 INT8 (1,1024,7,7) (1,67,7,7,16) |
0xff3e0000 0xff3ed000 0x0000d000 | 0x0000d000
29 Conv output55 INT8 (1,1024,1,1) (1,64,1,1,16) |
0xff3ed000 0xff3ed400 0x00000400 | 0x00000400
30 Softmax output56 INT8 (1,1000,1,1) (1,64,1,1,16) |
0xff3e0000 0xff3e0400 0x00000400 | 0x00000400
31 OutputOperator output57 FLOAT (1,1000,1,1) (1,1000,1,1) |
0xff3ae000 0xff3aefa0 0x00000fa0 | \
---------------------------------------------------------------------+---------
-------------------------+-----------
----------------------------------------
Total Weight Memory Size: 4260864
Total Internal Memory Size: 2157568
Predict Internal Memory RW Amount: 11068320
Predict Weight Memory RW Amount: 4260832
Predict SRAM Hit RW Amount: 6688768
----------------------------------------
```

上のテキスト チャートの SRAM ヒットは、現在のレイヤー テンソルによって占有される SRAM サイズです。これは、SRAM をオンにしない場合と比較して、サイズに対応する DDR 読み取りおよび書き込みデータの量が節約されることを意味します。

SRAM ヒット RW 量の予測は、モデル SRAM 全体の読み取りおよび書き込み予測であり、SRAM がオンになっていない場合と比較して、各フレームに保存できる DDR 読み取りおよび書き込みデータの量を示します。

注: Linux 環境のログはターミナルにリダイレクトされ、Android 環境のログは logcat にリダイレクトされます。

{% endraw %}
