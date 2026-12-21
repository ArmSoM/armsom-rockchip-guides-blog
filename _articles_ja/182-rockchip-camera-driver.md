---
title: Rockchipカメラセンサードライバ:V4L2、MCU高速ブート、AOVおよび同期
description: Rockchipカメラセンサードライバ:V4L2、MCU高速ブート、AOVおよび同期 — V1.1.0
excerpt: Rockchipカメラセンサードライバ:V4L2、MCU高速ブート、AOVおよび同期
translation_key: 182-rockchip-camera-driver
slug: 182-rockchip-camera-driver
lang: ja
date: '2026-10-24'
author: ArmSoM 編集部 · Rockchip 資料に基づく
category: camera
products: []
tags:
- ArmSoM
- Rockchip
- カメラ
- V4L2
- MCU
- AOV
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

中国語V1.1.0の技術的な内容を完了して下さい。 英語版PDFが存在しません。EN/RU/DEは全文です。 中国語のソースから5つの数字がすべて来て、中国のラベルを保持します。 ソーススコープ: RV1109/RV1126 と RK356X Linux4.19; RK3588、RK3576、RV1106/RV1103、RV1106B/RV1103B Linux5.10; RV1126B Linux6.1。 ArmSoM プラットフォーム参照のみ: ボード、カメラモジュール、SDK/BSP、パワー/IOMUX およびカーネル API を個別に適応させます。 ユニバーサルボードのサポートはありません。 ブート時間と失敗率は、ArmSoM測定ではなく、ソースのクレームです。 ハードウェアコマンドは実行されません。

> ソースの問題:プローブ/削除/ioctlの署名は、定義と表と異なる。それぞれが保持されます。 SC200AI_LGAIN、denominato/Ctrol/intput のスペルを重複し、クロス環境が不適切でないと推測されることはありません。 縦フリップは180°回転ではありません。 セクション6.5 パーセンテージ90%/9%/1%、MIPI 制限、目/足/終了値が普遍的な基準を検証されていません。 直接「50Ω～地面」を当てないでください。ハードウェアエンジニアは、実際のPHY、リファレンスデザイン、仕様を判断し、ダメージを回避しなければなりません。 定格、電源オフ、再接続前に、一時的なpower_offの変更を復元します。 内部テストパターンは、光学デッドピクセルを検証しません。

[ArmSoM Docs](https://docs.armsom.org/)・[RockchipLinux](https://github.com/rockchip-linux)

## 2. . デバッグの準備 {#2-preparation-for-debugging}

カメラドライバーをデバッグする前に、次の材料を用意します。

### 2.1 ホストの仕様を確認します {#21-verify-host-specifications}

ホストプラットフォームの最大のサポート解像度、上限入力周波数制限、最大1レーンレート、サポートされたレーンカウント、およびこのセンサーのインプットインターフェイスタイプを確認します。

### 2.2 センサーデータシート {#22-sensor-datasheet}

センサーメーカーのデータシートを入手して、供給電圧と電源オン/オフシーケンシングを確認します。プローブチェック用のチップID。露光時間とゲイン設定とフレームレートの変更;スレーブモードのサポート、マルチカメラ配線、構成を登録します。テストモードとHDRサポート。およびミラー/フリップ設定。

### 2.3 センサーは設定を初期化します {#23-sensor-initialize-settings}

センサー登録設定リストをメーカーから通常取得します。 解像度、フレームレート、レーンカウント、車線毎のレート、VTS、HTS、ビット幅、マスタークロックを指定します。 少なくとも標準解像度のシーケンスを用意し、プロジェクトが要求するように特別なビンニング/クロップシーケンスを追加します。 SmartSens の例: cleaned_0x2b_SC530AI_27Minput_1080Mbps_2lane_10bit_1920x1080_60fps.ini. そのファイル名は、センサーを識別します。 SC530AI, ホスト認証 MCLK 27Mhz, センサー対ホスト MIPI レート 1080Mbps/レーン, 2 レーン, 10 ビット, 1920x1080 (1080p), フレームレート 60pfs (ソースのスペル).

センサーメーカーから以下のテンプレートリクエスト設定をリクエストし、プロジェクトに適したエントリを選択します。

```text
sensor: XXXX
mclk: 24MHz/27Mhz/37.5Mhz
mode: raw8/raw10/raw12/raw16
output: 720p/1080p/1440p/... (resolution)
interface: mipi 1/2/4 Lane
frame rate: 30/60/120 fps
host: RK3588/RV1106/RV1103B/RV1126B/...
product: doorbell/doorbell/IPC/... (optional; source duplicates doorbell)
```

## 3. . ドライバー開発 {#3-driver-development}

### 3.1 ドライバーコードを書く {#31-writing-driver-code}

カーネル/ドライバ/メディア/i2c/ または同じメーカーの近くのモデルで、新しいセンサードライバーを同等に指定するセンサーに基づいてください。 以下の章では、RK-platform開発プロセスについて説明するためにSmartSens SC200AIを使用します。

#### 3.1.1 重要なセンサー変数 {#311-important-sensor-parameters}

センサーモード構造は重要なパラメータを定義します。 あらゆる解像度で正確に記入してください。

```text
struct XXXX_mode {
    u32 bus_fmt;    //输出像素格式
    u32 width;      //输出宽度
    u32 height;     //输出⾼度
    struct v4l2_fract max_fps; //最⼤输出帧率
    u32 hts_def;    //默认⾏总周期
    u32 vts_def;    //默认帧总周期
    u32 exp_def;    //默认曝光值
    u32 mipi_freq_idx;//链接频率索引值
    u32 bpp;        //每像素所⽤bit数
    const struct regval *reg_list; //寄存器列表
    u32 hdr_mode;   //宽动态模式
    u32 vc[PAD_MAX];//虚拟通道数组
};
```

supported_modes 配列は、プローブの初期化や解像度の変更時にサポートされた解像度、トロール、マッチングするためのモード構造を保存します。 SC200AI の例:

```text
static const struct sc200ai_mode supported_modes[] = {
    { // 1080p 30fps 线性配置参数
    .width = 1920,
    .height = 1080,
    .max_fps = {
        .numerator = 10000,
        .denominator = 300000,
    },
    .exp_def = 0x0080,
    .hts_def = 0x44C * 2,
    .vts_def = 0x0465,
    .bus_fmt = MEDIA_BUS_FMT_SBGGR10_1X10,
    .reg_list = sc200ai_linear_10_1920x1080_30fps_regs,
    .hdr_mode = NO_HDR,
    .bpp = 10,
    .mipi_freq_idx = 1,
    .vc[PAD0] = V4L2_MBUS_CSI2_CHANNEL_0,
},
{ // 540p 120fps 线性配置参数
    .width = 960,
    .height = 540,
    .max_fps = {
        .numerator = 10000,
        .denominator = 1200000,
    },
    .exp_def = 0x0080,
    .hts_def = 0x420,
    .vts_def = 0x249,
    .bus_fmt = MEDIA_BUS_FMT_SBGGR10_1X10,
    .reg_list = sc200ai_linear_10_960x540_120fps_regs,
    .hdr_mode = NO_HDR,
    .bpp = 10,
    .mipi_freq_idx = 0,
    .vc[PAD0] = V4L2_MBUS_CSI2_CHANNEL_0,
},
{ // 1080p 30fps 宽动态配置参数
    .width = 1920,
    .height = 1080,
    .max_fps = {
        .numerator = 10000,
        .denominator = 300000,
    },
    .exp_def = 0x0080,
    .hts_def = 0x44C * 2,
    .vts_def = 0x08CC,
    .bus_fmt = MEDIA_BUS_FMT_SBGGR10_1X10,
    .reg_list = sc200ai_hdr_10_1920x1080_regs,
    .hdr_mode = HDR_X2,
    .bpp = 10,
    .mipi_freq_idx = 1,
    .vc[PAD0] = V4L2_MBUS_CSI2_CHANNEL_1,
    .vc[PAD1] = V4L2_MBUS_CSI2_CHANNEL_0,//L->csi wr0
    .vc[PAD2] = V4L2_MBUS_CSI2_CHANNEL_1,
    .vc[PAD3] = V4L2_MBUS_CSI2_CHANNEL_1,//M->csi wr2
},
}
```

パラメーター:

bus_fmtはセンサー出力ピクセル配置です。 ベンダーのシーケンスは通常ビット幅(例:)を指定します。 10bit; BGGRはバイエルの注文を記述します。 ベイアの注文がまだイメージを生成しますが、カラーキャストで。

幅および高さは有効な出力次元であり、最も重要な変数は、一般にhtsおよびvtsより小さいです。

max_fpsは、モードの最大のフレームレート、denominato / numerator(ソースのスペル)です。 numeratorは一般的に変更されていません。 正確に30フレーム/秒のデノミネーターは300000です。

exp_defはデフォルト露出です。hts_defは1行あたりの合計ポイントです。vts_defはフレームごとの全ラインです。 初期化レジスタからすべてを設定します。 正しくないvts_defはフレーム率に影響を与えます。

global_reg_list 一般的な初期化レジスタを含んだり、空にしたりする。 reg_list ベンダーのレジスタシーケンスです。 hdr_mode 選択する NO_HDR 線形操作のためか HDR_X2/HDR_X3 2-/three-frame HDR の融合のため。

link_freq_idxはlink_freq_menu_itemsをインデックス化します。 メーカーは通常車線ごとのMbpsを与えます; MIPIはクロック エッジを、従ってクロック頻度半分の移動率サンプルします。 第一線のシーケンスは720Mbpsです、従ってMIPI/link_freqは360Mです。 誤った値でキャプチャを防止し、繰り返しチェックします。 bpp はピクセルごとにビットです。

リニアとHDRは、hdr_modeと仮想チャンネルの配列vcで異なります。 リニア:hdr_mode = NO_HDR、vc[PAD0] = V4L2_MBUS_CSI2_CHANNEL_0。 のりば: hdr_mode = HDR_X2/HDR_X3;vc[PAD0] = V4L2_MBUS_CSI2_CHANNEL_0;vc[PAD1] = V4L2_MBUS_CSI2_CHANNEL_0;vc[PAD2] = V4L2_MBUS_CSI2_CHANNEL_1; vc[PAD3] = V4L2_MBUS_CSI2_CHANNEL_1.

#### 3.1.2 重要なセンサーは登録します {#312-important-sensor-registers}

センサードライバーの開発には以下の重要な登録簿を使用しております。メーカーやモデルにより詳細が異なります。

##### 3.1.2.1 チップ ID {#3121-chip-id}

チップIDは、ドライバーのロード中に各センサーを識別します。 プローブインターフェイスは、それをチェックします。 ソースは、通常の認識の証拠として正しいIDを扱います。 I2Cは通信を読み書きし、電圧を供給します。

```text
#define CHIP_ID                 0xcb1c
#define SC200AI_REG_CHIP_ID     0x3107
```

チップIDがない場合もございます。 認識と添付ファイルを確認するには、既読のレジスタを1つ以上読み、デフォルト値をチェックします。

##### 3.1.2.2 Ctrolモード {#3122-ctrol-mode}

ストリームスタート/ストップコントロールレジスタは、他のすべてのセンサーレジスタが正常にプログラムされている後に通常書かれています。

```text
#define SC200AI_REG_CTRL_MODE       0x0100
#define SC200AI_MODE_SW_STANDBY     0x0
#define SC200AI_MODE_STREAMING      BIT(0)
```

レジスタシーケンスでこのレジスタを構成しないでください。 インターフェイスの開始/停止は別々に記述を制御します。

##### 3.1.2.3 露光レグ {#3123-exposure-reg}

露出制御レジスタは、リニアモードとHDRモードと異なる場合があります。センサーマニュアルを参照してください。

```text
#define SC200AI_REG_EXPOSURE_H      0x3e00  //⻓曝光最⾼位
#define SC200AI_REG_EXPOSURE_M      0x3e01  //⻓曝光中间位
#define SC200AI_REG_EXPOSURE_L      0x3e02  //⻓曝光最低位
#define SC200AI_REG_SEXPOSURE_H     0x3e22  //短曝光最⾼位
#define SC200AI_REG_SEXPOSURE_M     0x3e04  //短曝光中间位
#define SC200AI_REG_SEXPOSURE_L     0x3e05  //短曝光最低位
#define SC200AI_EXPOSURE_MIN        1       //最新曝光⾏，⼀般不改，除⾮sensor有最⼩曝光限制
#define SC200AI_EXPOSURE_STEP       1       //曝光步进，⼀般不⽤修改
```

エクスポージャーレジスタは16bitを超えることができます。例えば、24bitの値は高、中低バイトを持ち、複数の書き込みが必要です。 長尺・短枠の露出は別冊の書き込みが必要になる場合があります。 利益は特定の式を必要とするかもしれません:アナログの利益は線形かテーブル ベースであるかもしれません;デジタル利益はQ8.8のような固定ポイントで表わす浮遊点要因かもしれません。

##### 3.1.2.4 利益のreg {#3124-gain-reg}

アナログとデジタルのゲインを制御する。 それぞれ粗い利益(通常整数部分)および良い利益(通常僅か部分)があるかもしれません。

アナログゲインは、ADC前のアナログ領域にセンサー電圧を増幅します。 デジタルゲインよりもノイズに影響しますが、その範囲は制限され、過剰なゲインの増加ノイズと非線形歪みが増加します。 登録番号:ANA_GAIN(粗い)、ANA_FINE_GAIN(ファイン)

デジタルゲインは、生のデジタル値の多重化など ADCの後の10bit/12bit。 シンプルで柔軟性があり、騒音や量子化エラーを増幅し、特に低光の色のノイズ。 登録番号:DIG_GAIN(粗い)、DIG_FINE_GAIN(ファイン)

ゲイン調整により、低光の明るさが向上します。AEは、ゲインと露出時間を動的に調整し、ターゲットの明るさに達することができます。これにより、イメージSNRとダイナミックレンジが制御されます。

```text
#define SC200AI_REG_DIG_GAIN        0x3e06  //数字主增益
#define SC200AI_REG_DIG_FINE_GAIN   0x3e07  //数组精增益
#define SC200AI_REG_ANA_GAIN        0x3e08  //模拟主增益
#define SC200AI_REG_ANA_FINE_GAIN   0x3e09  //模拟精增益
#define SC200AI_REG_SDIG_GAIN       0x3e10  //短帧的数字主增益
#define SC200AI_REG_SDIG_FINE_GAIN  0x3e11  //短帧的数组精增益
#define SC200AI_REG_SANA_GAIN       0x3e12  //短帧的模拟主增益
#define SC200AI_REG_SANA_FINE_GAIN  0x3e13  //短帧的模拟精增益
#define SC200AI_GAIN_MIN            0x0040  //增益最⼩值
#define SC200AI_GAIN_MAX            (54 * 32 * 64)       //53.975*31.75*64 增益最⼤值
#define SC200AI_GAIN_STEP           1   //增益步进
#define SC200AI_GAIN_DEFAULT        0x0800  //默认增益值
#define SC200AI_LGAIN               0   //⻓帧增益
#define SC200AI_SGAIN               1   //短帧增益
```

HDRでは、長尺/短枠の利得を別途必要とされます。 ソース名は、区別SC200AI_LGAINとSC200AI_LGAINの両方で、この重複した識別子は保留中の検証です。

##### 3.1.2.5 グループホールド {#3125-group-hold}

グループでは、露出(シャッター)、ゲイン、CMOSセンサーのアップデートを同期させています。 1フレームのキャプチャ時、アナログ/デジタルゲインやライン露出時間などの関連パラメータは、ストリップ、不均等な明るさ、または部分的に過剰/偏った画像を避けるために一貫して残さなければならない。 これらのパラメータは、通常変更がすぐにではなく、次のフレーム/ライン境界で効果を取るレジスタを介して書かれています。 キャプチャ中に更新すると、古い値と別の部分の新しい値を使用して画像の一部を残すことができます。表示された境界または異常を作成します。 グループ 更新タイミングを凍結するので、すべての変更が指定されたインスタンスで一緒に効果をとります。

```text
#define SC200AI_REG_GROUP_HOLD      0x3812 //group hold 控制寄存器
#define SC200AI_GROUP_HOLD_START    0x00  //开启Group Hold（冻结参数更新）即：Group Hold Start
#define SC200AI_GROUP_HOLD_END      0x30  //关闭Group Hold（释放参数更新)即：Group Hold End
```

##### 3.1.2.6 テストパターン {#3126-test-pattern}

実際の光学画像ではなく、内部的に生成されたパターンを出力するCMOS/CCDモードを選択するためのテストパターンレジスタです。 この合成画像は、テスト、デバッグ、検証をサポートしています。 典型的なパターンは、カラーバー、グラデーション、チェックボード、ソリッド赤/緑/青/黒/白、グリッド、固定パターンノイズ(FPN)です。

###### 3.1.2.6.1 試験パターンのアプリケーション {#31261-test-pattern-applications}

1. センサー検証/デバッグ センサーイメージデータ出力、MIPI CSI-2の操作/データパス、解像度、RAW/RGB/YUVフォーマットを素早くチェックし、ISPやダウンストリームモジュールによる正しい受信/処理を行います。 例えば、最初の電源オンの後、センサーは実際のレンズや光源なしで確認することができます。

パターンを有効にした後、カラーバーやグラデーションが表示/デバッグツールに表示される場合、センサーとデータパスは基本的に機能します。

2. ISP デバッグとアルゴリズム検証。 パターンをテストすることで、デモサック、3A、ガンマ、CSC、シャープニングなどのブロックが確認でき、異なる入力で処理を比較し、色再現、明るさ、コントラスト、ノイズ抑制をチェックします。 既知の制御可能な入力は量的な分析および調整に適します。 ソリッドレッド入力は、白いバランス/色の補正の問題を公開し、赤のままにする必要があります。 グラデーションテストガンマ、ダイナミックレンジ、トーンマッピング。

3. カメラモジュールのデバッグ/キャリブレーション。 生産/キャリブレーション中、レンズモジュール+センサー+ISPデータパスを検証し、AF/AE/AWBテストをシミュレートし、実際の照明なしで基本的な機能チェックを行います。

4. 故障分離。 色のキャスト、破損、ストライプ、または全黒/白の出力のために、パターンを有効にします。 通常のパターンは、光学(汚れレンズ/光なし)や、実際のスレン入力を示唆しています。異常なパターンは、センサー、MIPI、ISP、またはパワーを示唆しています。 そのため、電気・データ処理の問題から光学リンクの問題を分離します。

5. 工場テスト。 ソースは、自動センサー出力チェック、デッド/ホットピクセル、固定ノイズチェック、データの整合性、色の精度、ダイナミックレンジの検証をリストします。

###### 3.1.2.6.2 共通テストパターンタイプ {#31262-common-test-pattern-types}

| 試験パターン | 説明 | 利用条件 |
| --- | --- | --- |
| 固体色 | 全体像 1 色: 赤/緑/青/黒/白 | 色チャネル、欠陥ピクセル |
| カラーバー | TVスタイルのカラーバー:赤/緑/青/黒/白のコンビネーション | 色出力、ISP処理 |
| グラデーション | 黒い白かRGBの転移を滑らかにして下さい | ダイナミックレンジ、ガンマ、トーンマッピング |
| チェックボード | 黒い/白い正方形を交換して下さい | シャープネス、エッジ加工、圧縮 |
| 移動パターン | センサーでサポートされているパターンの変更 | タイミング、緩衝、待ち時間 |
| ランダム/ノイズパターン | 騒音を模倣 | ノイズ抑制アルゴリズム |
| クロスハッチ/格子 | クロスライングリッド | 幾何学的な歪み、直線 |

```text
#define SC200AI_REG_TEST_PATTERN        0x4501 //测试图案控制寄存器
#define SC200AI_TEST_PATTERN_BIT_MASK   BIT(3) //测试图案开启掩码
```

##### 3.1.2.7 VTSの {#3127-vts}

HTSとVTSはCMOSイメージセンサー(CIS)とカメラモジュールの重要なタイミングパラメータです。 VTSは、垂直合計時間または縦の合計線を意味します。 アクティブおよび空白行を含む、完全なフレームの総行/時刻。 通常、フレームレートとVTSに応じて、時間(例:ms)に変換できます。 以下が含まれます:

1. アクティブライン:実際の画像データ行、例えば 1920x1080 の 1080 のための 1080。

2. VSYNC(垂直同期)

3. フレームの切換えおよび内部処理のための縦の空白/前部ポーチ/背部ポーチ。 VTS = アクティブライン + 垂直空白行。 HTS/VTS の解像度とフレームレートの関係:

1. フレームレート計算(FPS)。 主方式:

`FPS = PCLK / (HTS × VTS)`

PCLKはピクセルクロック、通常MHzまたはHzで、ピクセルクロックを1秒あたりの伝達する周期を示します。

HTSは、ライン(ラインの長さ)ごとの総クロックサイクルです。 VTSはフレームごとに合計行です。 一緒にフレームレートを決定します。 VTS/垂直ブランクを減らすか、PCLKを増加することによってFPSを高めて下さい。 より低い光の露出のために、例えばFPSを減らすために、VTSを増加するか、またはPCLKを減らすため。 主HTS/VTSの相違:

| アイテム | HTS(横合計) | VTS(縦方向合計) |
| --- | --- | --- |
| インフォメーション | 横、一ライン内の | 縦、1つのフレーム内の |
| 意味 | ライン、アクティブピクセル+ブランキングごとの合計クロック | フレーム、活動的な+空白ごとの合計ライン |
| 含まれるもの | アクティブピクセル+ HSYNC +水平な空白 | アクティブライン+ VSYNC +垂直ブランキング |
| 効果 | ライン周波数、データ転送タイミング | フレーム率、フレームの時間 |
| フレーム率 | FPS = PCLK / (HTS × VTS) の | VTSの増減はFPSを下げます。 減少すると、それが増えます |
| ユニット | クロックサイクル/ピクセルクロック | ライン |
| 典型的な構成 | センサーラインタイミングレジスタ | センサーフレームタイミングレジスタ |

```text
#define SC200AI_REG_VTS_H       0x320e
#define SC200AI_REG_VTS_L       0x320f
```

##### 3.1.2.8 ミラー/フリップ {#3128-mirror--flip}

ミラー/フリップは制御センサー出力のオリエンテーションを登録します:左右または上下幾何学的な変形。

1. ミラーのように、水平方向にXに沿って左と右を反転します。 水平方向の設置かレンズのオリエンテーションがイメージを逆転させるときミラー/横のフリップ ビットを置いて下さい。

2. 縦にYに沿って上と下を交換するフリップ。 源泉は、この点を180°回転させたり天井から下ろしてみると、アナログが保持されているが、垂直方向の反射だけでは180°回転ではない。 センサー機能:

縦の反射のためのフリップ/縦のフリップ ビットを、通常上側のセンサーのために置きままたは表示オリエンテーションに一致させます。 ミラー/フリップ効果を結合しました:

| 設定 | 効果 | 出演者: |
| --- | --- | --- |
| ミラー無し/フリップ無し | ノーマル | 不反転、通常の閲覧方向(デフォルト) |
| ミラー | 左/右反転 | 鏡のように |
| フリップ | トップ/ボトム反転 | アップサイドダウン写真 |
| ミラー+フリップ | 横+縦方向反射=180°回転 | 逆方向全方向; 180°回転する |

ソニー、オムニビジョン、スマートセンサー、ギャラクシーコア、OnsemiなどのほとんどのCMOSセンサーは、登録者によるミラー/フリップの設定を行います。

```text
#define SC200AI_FLIP_MIRROR_REG     0x3221 // 镜像翻转控制寄存器

#define SC200AI_FETCH_MIRROR(VAL, ENABLE)   (ENABLE ? VAL | 0x06 : VAL & 0xf9)//设置镜像
#define SC200AI_FETCH_FLIP(VAL, ENABLE)     (ENABLE ? VAL | 0x60 : VAL & 0x9f)//设置翻转
```

3. ミラー/フリップをv4l2-ctlと置きます

```text
// /dev/v4l-subdev2节点对应 Sensor ⼦设备节点。参考5.4 章节
v4l2-ctl --set-ctrl=horizontal_flip=1 -d /dev/v4l-subdev2  # 启⽤⽔平镜像
v4l2-ctl --set-ctrl=horizontal_flip=0 -d /dev/v4l-subdev2  # 禁⽤⽔平镜像

v4l2-ctl --set-ctrl=vertical_flip=1 -d /dev/v4l-subdev2    # 启⽤垂直翻转
v4l2-ctl --set-ctrl=vertical_flip=0  -d /dev/v4l-subdev2   # 禁⽤垂直翻转

v4l2-ctl --set-ctrl=horizontal_flip=1 --set-ctrl=vertical_flip=1 -d /dev/v4l-subdev2
 # 同时启⽤镜像和翻转
v4l2-ctl --set-ctrl=horizontal_flip=0 --set-ctrl=vertical_flip=0  -d /dev/v4l-subdev2#
同时禁⽤镜像和翻转
```

### 3.2 ドライバーフレームワーク {#32-driver-framework}

カメラセンサーはI2C上のホストと通信します。 ドライバーは I2C デバイスドライバとして実装され、V4L2 サブデベロッパを使用して、ホストドライバーとやり取りします。

#### 3.2.1 データ型 {#321-data-types}

##### 3.2.1.1 struct i2c_driver を指示します {#3211-struct-i2c_driver}

説明: I2Cデバイスドライバ情報。 定義:

```text
struct i2c_driver {
    ...

    /* Standard driver model interfaces */
    int (*probe)(struct i2c_client *client, const struct i2c_device_id *id);
    int (*remove)(struct i2c_client *client);
    ...
    struct device_driver driver;
    const struct i2c_device_id *id_table;
    ...
};
```

会員:

| メンバー | データ型 | 説明 |
| --- | --- | --- |
| プローブ | int (*) (i2c_client *を指示して下さい) | ドライバーがデバイスと一致するときに呼び出されるデバイスプロービング機能 |
| 削除 | void (*) (i2c_client *を指示して下さい) | デバイス残渣洗浄機能 |
| ドライバー | device_driver を指示して下さい | コアドライバ構造;.probeは、DTSファイルで互換性のあるof_match_tableのマッチで対応する場合に呼び出されます |
| id_table | 制約はi2c_device_idを指示します * | デバイスマッチングテーブル。of_match_tableとDTS登録デバイスでカーネルが一致しない場合は、このテーブルを使用します |

例:

```text
#if IS_ENABLED(CONFIG_OF)
static const struct of_device_id sc200ai_of_match[] = {
    { .compatible = "smartsens,sc200ai" },
    {},
};
MODULE_DEVICE_TABLE(of, sc200ai_of_match);
#endif

static const struct i2c_device_id sc200ai_match_id[] = {
    { "smartsens,sc200ai", 0 },
    { },
};

static struct i2c_driver sc200ai_i2c_driver = {
    .driver = {
        .name = SC200AI_NAME,
        .pm = &sc200ai_pm_ops,
        .of_match_table = of_match_ptr(sc200ai_of_match),
    },
    .probe      = &sc200ai_probe,
    .remove     = &sc200ai_remove,
    .id_table   = sc200ai_match_id,
};

static int __init sensor_mod_init(void)
{
    return i2c_add_driver(&sc200ai_i2c_driver);
}

static void __exit sensor_mod_exit(void)
{
    i2c_del_driver(&sc200ai_i2c_driver);
}
```

##### 3.2.1.2 は v4l2_subdev_ops を指示します {#3212-struct-v4l2_subdev_ops}

説明: v4l2_subdev_ops は、センサー、ISP、デコーダなどのハードウェアのインターフェイスを定義するコア V4L2 サブデバイス操作構造です。 定義:

```text
struct v4l2_subdev_ops {
    const struct v4l2_subdev_core_ops   *core;
    const struct v4l2_subdev_video_ops  *video;
    const struct v4l2_subdev_pad_ops    *pad;
    ...
};
```

会員:

| 会員タイプ | 構造: | 機能 | 適当なハードウェア |
| --- | --- | --- | --- |
| コア業務 | const struct v4l2_subdev_core_ops *コア | 基本制御(パワー/インタールプ/ロギングなど) | すべてのサブデバイス |
| ビデオストリーム制御 | const struct v4l2_subdev_video_ops *ビデオ | ビデオストリームパラメータ(フレームレート/フォーマット/ HDRなど) | センサー/ISP/エンコーダ |
| パッド制御 | const struct v4l2_subdev_pad_ops *パッド | ピクセル形式/解像度/作物設定(クリティカル) | センサー/ISP/MIPI-CSI の受信機 |

例:

```text
static const struct v4l2_subdev_ops sc200ai_subdev_ops = {
    .core   = &sc200ai_core_ops,
    .video  = &sc200ai_video_ops,
    .pad    = &sc200ai_pad_ops,
};
```

##### 3.2.1.3 struct v4l2_subdev_core_ops {#3213-struct-v4l2_subdev_core_ops}

説明: V4L2 サブデバイスドライバでコア制御機能を実装する操作。 定義:

```text
struct v4l2_subdev_core_ops {
    ...
    long (*ioctl)(struct v4l2_subdev *sd, unsigned int cmd, void *arg);
#ifdef CONFIG_COMPAT
    long (*compat_ioctl32)(struct v4l2_subdev *sd, unsigned int cmd,
                   unsigned long arg);
#endif
    int (*s_power)(struct v4l2_subdev *sd, int on);
    ...
};
```

会員:

| 会員機能 | プロトタイプ | 機能 | 典型的なRKセンサーの実装 |
| --- | --- | --- | --- |
| s_power | int (*) (v4l2_subdev *sd、int)を指示して下さい | 制御力の状態:装置力をオン/オフ回して下さい | PWDN/RESET ピンレベルのシーケンスと PMIC のパワータイミングを制御(on=1 の電源を出力します。on=0 はダウンします) |
| compat_ioctl32 | 長 (*compat_ioctl32) (v4l2_subdev *sd の署名されていない int cmd の符号なしの長い arg) |  | 64ビットカーネルで32ビットアプリケーション用のプライベート機能を実行し、ユーザースペースから転送されたデータを処理 |
| ioctlの | int (*)(v4l2_subdev *sd、符号なしのint cmd、void *argを指示して下さい) | プライベートカスタムコマンド(標準外V4L2コマンド)を処理します。 | 特定の機能を実行し、システムIOctlコールに応答 |

例:

```text
static const struct v4l2_subdev_core_ops sc200ai_core_ops = {
    .s_power = sc200ai_s_power,
    .ioctl = sc200ai_ioctl,
#ifdef CONFIG_COMPAT
    .compat_ioctl32 = sc200ai_compat_ioctl32,
#endif
};c
```

以下のプライベート ioctl コマンドは、モジュール情報とクエリ/構成 OTP 情報をクエリします。

| プライベート ioctl | 説明 |
| --- | --- |
| RKMODULE_GET_MODULE_INFO | モジュール情報の取得 |
| PREISP_CMD_SET_HDRAE_EXP | HDR の露出を置いて下さい |
| RKMODULE_SET_HDR_CFG | HDRモードを設定します。 ノーマル/リニアとHDRを切り替えます。 ドライバーは、設定セットの両方をサポートする必要があります |
| RKMODULE_GET_HDR_CFG | 現在のHDRモードを取得する |
| RKMODULE_SET_CONVERSION_GAIN | 線形モード転換の利益を、サポートします等置って下さい imx347/os04a10;任意センサーがそれに欠ければ |

##### 3.2.1.4 struct v4l2_subdev_video_ops {#3214-struct-v4l2_subdev_video_ops}

説明: ビデオデバイス制御インターフェイス。 定義:

```text
struct v4l2_subdev_video_ops {
    ...
    int (*s_stream)(struct v4l2_subdev *sd, int enable);
    int (*g_frame_interval)(struct v4l2_subdev *sd,
                struct v4l2_subdev_frame_interval *interval);
    int (*s_frame_interval)(struct v4l2_subdev *sd,
                struct v4l2_subdev_frame_interval *interval);
    ...

};
```

会員:

| メンバー | 説明 |
| --- | --- |
| .g_frame_interval | VIDIOC_SUBDEV_G_FRAME_INTERVAL ioctlのコールバック |
| .s_stream | ドライバーに通知するキーインターフェイスはビデオストリーミングを開始/停止します |
| .s_frame_interval | 動的にセンサーフレームレート/インターバルを変更します。コア調整コールバック |

例:

```text
static const struct v4l2_subdev_video_ops sc200ai_video_ops = {
    .s_stream = sc200ai_s_stream,
    .g_frame_interval = sc200ai_g_frame_interval,
    .s_frame_interval = sc200ai_s_frame_interval,
};
```

##### 3.2.1.5 struct v4l2_subdev_pad_ops {#3215-struct-v4l2_subdev_pad_ops}

説明: サブデバイスピクセル形式の交渉、クロップ、スケーリング、フレームレイアウトのコールバック。 RKセンサードライバーでは、センサー→ISP→メモリパイプラインの設定のキーインターフェイスです。 定義:

```text
struct v4l2_subdev_pad_ops {
    ...
    int (*enum_mbus_code)(struct v4l2_subdev *sd,
                  struct v4l2_subdev_pad_config *cfg,
                  struct v4l2_subdev_mbus_code_enum *code);
    int (*enum_frame_size)(struct v4l2_subdev *sd,
                   struct v4l2_subdev_pad_config *cfg,
                   struct v4l2_subdev_frame_size_enum *fse);
    int (*enum_frame_interval)(struct v4l2_subdev *sd,
                   struct v4l2_subdev_pad_config *cfg,
                   struct v4l2_subdev_frame_interval_enum *fie);
    int (*get_fmt)(struct v4l2_subdev *sd,
               struct v4l2_subdev_pad_config *cfg,
               struct v4l2_subdev_format *format);
    int (*set_fmt)(struct v4l2_subdev *sd,
               struct v4l2_subdev_pad_config *cfg,
               struct v4l2_subdev_format *format);
    int (*get_selection)(struct v4l2_subdev *sd,
                 struct v4l2_subdev_pad_config *cfg,
                 struct v4l2_subdev_selection *sel);
    int (*set_selection)(struct v4l2_subdev *sd,
                 struct v4l2_subdev_pad_config *cfg,
                 struct v4l2_subdev_selection *sel);
    int (*get_edid)(struct v4l2_subdev *sd, struct v4l2_edid *edid);
    int (*set_edid)(struct v4l2_subdev *sd, struct v4l2_edid *edid);
    int (*dv_timings_cap)(struct v4l2_subdev *sd,
                  struct v4l2_dv_timings_cap *cap);
    int (*enum_dv_timings)(struct v4l2_subdev *sd,
                   struct v4l2_enum_dv_timings *timings);
    ...

    int (*get_mbus_config)(struct v4l2_subdev *sd, unsigned int pad,
                   struct v4l2_mbus_config *config);
    int (*set_mbus_config)(struct v4l2_subdev *sd, unsigned int pad,
                   struct v4l2_mbus_config *config);
};
```

会員:

| メンバー | 説明 |
| --- | --- |
| enum_mbus_code | メディア・バス・ピクセルのフォーマットを列挙する; レポート・センサーRAW/YUV、例えば。 MEDIA_BUS_FMT_SRGGB10_1X10. の特長 |
| get_fmt | 解像度/ピクセルのフォーマットを取得するなど 電圧: 1920x1080@SRGGB10. |
| set_fmt | 解像度/ピクセル形式を設定します。最も重要な機能。 e.g の設定 1920x1080 と NV12 は、MIPI ストリームに影響します。 |
| enum_frame_size | ピクセル形式に対する解像度の列挙など UYVY のための 640x480/1280x720。 |
| enum_frame_interval | フォーマット/解像度のフレームレートを列挙する;現在のモード解像度/レートを報告する。 |
| get_selection | 作物/スケール領域(読み取り/書き込み領域、出力サイズ)を取得する。 デジタルズームまたは小型低電力領域。 |
| set_selection | 作物/スケール領域の設定、プレビューで1080p領域を使用する。 |
| get_edid/set_edid | ハンドルの延長表示同一証明データ;HDMIの受信機は、通常センサーのドライバーによって無視されます。 |
| dv_timings_cap | 対応するデジタルビデオのタイミング基準を、HDMITX/RXのみ取得します。 |
| enum_dv_timings | デジタルビデオのタイミングを列挙する。HDMITX/RXのみ。 |
| get_mbus_config | メディアバスの設定などを取得します。 MIPI D-PHY; 報告車線は V4L2_MBUS_CSI2_4LANE および時計モード V4L2_MBUS_CSI2_CONTINUOUS_CLOCK を数えます。 |
| set_mbus_config | バス構成を設定。 動的にMIPIを変更します。例:2-lane/4-lane. |

例:

```text
static const struct v4l2_subdev_pad_ops sc200ai_pad_ops = {
    .enum_mbus_code = sc200ai_enum_mbus_code,
    .enum_frame_size = sc200ai_enum_frame_sizes,
    .enum_frame_interval = sc200ai_enum_frame_interval,
    .get_fmt = sc200ai_get_fmt,
    .set_fmt = sc200ai_set_fmt,
    .get_mbus_config = sc200ai_g_mbus_config,
};
```

##### 3.2.1.6 は v4l2_ctrl_ops を指示します {#3216-struct-v4l2_ctrl_ops}

説明: v4l2_ctrl_ops は、暴露、ゲイン、白バランス、その他のセンサーパラメーターを動的に制御するための V4L2 コントロールフレームワークのコア操作です。 Rockchipでは、アプリケーション設定リクエストの標準的なインターフェイスを提供し、userspace コントロールをハードウェア登録操作にリンクします。 定義:

```text
struct v4l2_ctrl_ops {
    ...
    int (*s_ctrl)(struct v4l2_ctrl *ctrl);
};
```

会員:

| メンバー | 機能 | 典型的なRockchipの実装 |
| --- | --- | --- |
| s_ctrl | 制御値の設定(最も重要) | ユーザスペース値をハードウェアレジスタに書き込む、例えばexpo/gain |

例:

```text
static int sc200ai_set_ctrl(struct v4l2_ctrl *ctrl)
{
    struct sc200ai *sc200ai = container_of(ctrl->handler,
                           struct sc200ai, ctrl_handler);
    struct i2c_client *client = sc200ai->client;

    ...

    if (!pm_runtime_get_if_in_use(&client->dev))
        return 0;

    switch (ctrl->id) {
    case V4L2_CID_EXPOSURE:
        dev_dbg(&client->dev, "set exposure value 0x%x\n", ctrl->val);
        ...
        break;
    case V4L2_CID_ANALOGUE_GAIN:
        dev_dbg(&client->dev, "set gain value 0x%x\n", ctrl->val);
        ...
        break;
    case V4L2_CID_VBLANK:
        dev_dbg(&client->dev, "set blank value 0x%x\n", ctrl->val);
        ...
        break;
    case V4L2_CID_TEST_PATTERN:
        ...
        break;
    case V4L2_CID_HFLIP:
        ...
        break;
    case V4L2_CID_VFLIP:
        ...
        break;
    default:
        dev_warn(&client->dev, "%s Unhandled id:0x%x, val:0x%x\n",
             __func__, ctrl->id, ctrl->val);
        break;
    }

    pm_runtime_put(&client->dev);

    return ret;
}

static const struct v4l2_ctrl_ops sc200ai_ctrl_ops = {
    .s_ctrl = sc200ai_set_ctrl,
};
```

#### 3.2.2 API の {#322-apis}

##### 3.2.2.1 xxxx_set_fmt {#3221-xxxx_set_fmt}

説明: センサー出力フォーマットを設定します。 ドライバーは複数の解像度に対応できます。set_fmtは要求された解像度を渡し、ドライバーは最も近いマッチを見つけます。 リニア/HDR 切り替えは、この関数が使用せず、プライベート ioctl コマンドは使用しません。 スイッチングは、線形モードとHDRモードで等しい解像度を必要とします。 シンタックス:

```text
static int xxxx_set_fmt(struct v4l2_subdev *sd,
                        struct v4l2_subdev_pad_config *cfg,
                        struct v4l2_subdev_format *fmt)
```

パラメーター:

| パラメータ | 説明 | インフォメーション |
| --- | --- | --- |
| *SD | ポインターv4l2サブデフ構造 | 入力 |
| *cfg | サブデフパッド情報構造へのポインタ | 入力 |
| *fmt | パッドレベルのメディアバスフォーマット構造へのポインター | 入力 |

値を返す:

| 戻り値 | 説明 |
| --- | --- |
| 0 | 成功 |
| ノンゼロ | 失敗 |

注意: カーネル6.1は、v4l2_subdev_pad_config *cfgをv4l2_subdev_state * sd_stateに置き換えます。

##### 3.2.2.2 xxxx_get_fmt {#3222-xxxx_get_fmt}

説明: 現在のセンサー出力フォーマットを取得します。 xxx_mode を指示すると、いくつかの解像度が含まれている場合があります。初期化は 1 つを選択するか、set_fmt は変更します。 get_fmtは、現在の設定を確認します。 RK3588 の前に、fmt-&gt;reserved[0] はデバイスの仮想チャネルを報告し、このパラメータはデフォルトではなくチャンネルを指定できるようにします。 RK3588 は、ioctl RKMODULE_GET_CHANNEL_INFO を使用して、チャンネル情報を取得しています。 シンタックス:

```text
static int xxxx_get_fmt(struct v4l2_subdev *sd,
                        struct v4l2_subdev_pad_config *cfg,
                        struct v4l2_subdev_format *fmt)
```

パラメーター:

| パラメータ | 説明 | インフォメーション |
| --- | --- | --- |
| *SD | ポインターv4l2サブデフ構造 | 入力 |
| *cfg | サブデフパッド情報構造へのポインタ | 入力 |
| *fmt | パッドレベルのメディアバスフォーマット構造へのポインター | 出力 |

値を返す:

| 戻り値 | 説明 |
| --- | --- |
| 0 | 成功 |
| ノンゼロ | 失敗 |

注意: カーネル6.1は、v4l2_subdev_pad_config *cfgをv4l2_subdev_state * sd_stateに置き換えます。

##### 3.2.2.3 xxxx_enum_mbus_code {#3223-xxxx_enum_mbus_code}

説明:センサー出力バスフォーマットを列挙する。 静的構造のxxx_mode変数には、サポートされている解像度が含まれています。そのエントリから列挙されたバスフォーマットを返します。 シンタックス:

```text
static int xxxx_enum_m bus_code(struct v4l2_subdev *sd,
                                struct v4l2_subdev_pad_config *cfg,
                                struct v4l2_subdev_mbus_code_enum *code)
```

パラメーター:

| パラメータ | 説明 | インフォメーション |
| --- | --- | --- |
| *SD | ポインターv4l2サブデフ構造 | 入力 |
| *cfg | サブデフパッド情報構造へのポインタ | 入力 |
| *コード | 媒体バスフォーマットの列挙構造へのポインター | 出力 c (ソースのスペル) |

値を返す:

| パラメータ | 説明 | インフォメーション |
| --- | --- | --- |
| *SD | ポインターv4l2サブデフ構造 | 入力 |
| *cfg | サブデフパッド情報構造へのポインタ | 入力 |
| *コード | 媒体バスフォーマットの列挙構造へのポインター | 出力 |

注意: カーネル6.1は、v4l2_subdev_pad_config *cfgをv4l2_subdev_state * sd_stateに置き換えます。

##### 3.2.2.4 xxxx_enum_frame_sizes {#3224-xxxx_enum_frame_sizes}

説明:センサー出力サイズを列挙します。 静的構造のxxx_mode変数には、サポートされている解像度が含まれています。 エントリのサイズをエントリから返します。 シンタックス:

```text
static int xxxx_enum_frame_sizes(struct v4l2_subdev *sd,
                                struct v4l2_subdev_pad_config *cfg,
                                struct v4l2_subdev_frame_size_enum *fse)
```

パラメーター:

| パラメータ | 説明 | インフォメーション |
| --- | --- | --- |
| *SD | ポインターv4l2サブデフ構造 | 入力 |
| *cfg | サブデフパッド情報構造へのポインタ | 入力 |
| *fse | 媒体バスフレームのサイズの構造へのポインター | 出力 |

値を返す:

| 戻り値 | 説明 |
| --- | --- |
| 0 | 成功 |
| ノンゼロ | 失敗 |

注意: カーネル6.1は、v4l2_subdev_pad_config *cfgをv4l2_subdev_state * sd_stateに置き換えます。

##### 3.2.2.5 xxxx_g_frame_interval {#3225-xxxx_g_frame_interval}

説明: センサー出力フレーム間隔を取得します。 静的構造は、xxx_mode の設定で最大フレームレートを指定します。 ドライバーは、vblankを増加させることでフレームレートを削減します。 実際のフレームレートを報告するには、デフォルトと現在のvblankを使用して変換し、更新された間隔をアプリケーションに返します。 シンタックス:

```text
static int xxxx_g_frame_interval(struct v4l2_subdev *sd,
                                struct v4l2_subdev_frame_interval *fi)
```

パラメーター:

| パラメータ | 説明 | インフォメーション |
| --- | --- | --- |
| *SD | ポインターv4l2サブデフ構造 | 入力 |
| *フィ | パッドレベルのフレームレート構造へのポインター | 出力 |

値を返す:

| 戻り値 | 説明 |
| --- | --- |
| 0 | 成功 |
| ノンゼロ | 失敗 |

##### 3.2.2.6 xxxx_s_stream {#3226-xxxx_s_stream}

説明:ストリーム入力/出力を設定します。 引数は start_stream または stop_stream を選択します。 start_stream は初期化レジスタ配列をプログラムし、露出パラメータを初期化し、データストリーミングを有効にします。stop_stream はストリームオフレジスタを書きます。 シンタックス:

```text
static int xxxx_s_stream(struct v4l2_subdev *sd, int on)
```

パラメーター:

| パラメータ | 説明 | インフォメーション |
| --- | --- | --- |
| *SD | ポインターv4l2サブデフ構造 | 入力 |
| に | 1: ストリーム出力を開始します。 0: 停止 | 入力 |

値を返す:

| 戻り値 | 説明 |
| --- | --- |
| 0 | 成功 |
| ノンゼロ | 失敗 |

##### 3.2.2.7 xxxx_runtime_resume {#3227-xxxx_runtime_resume}

説明: センサーのパワーアップコールバック。 パワーアップを実装することで、他のセンサー駆動コードや上位ドライバーがpm_runtime_get_syncで電源を供給することができます。 シンタックス:

```text
static int xxxx_runtime_resume(struct device *dev)
```

パラメーター:

| パラメータ | 説明 | インフォメーション |
| --- | --- | --- |
| *開発 | デバイス構造へのポインター | 入力 |

値を返す:

| 戻り値 | 説明 |
| --- | --- |
| 0 | 成功 |
| ノンゼロ | 失敗 |

##### 3.2.2.8 xxxx_runtime_suspend {#3228-xxxx_runtime_suspend}

説明: センサーのパワーダウンコールバック。 その他センサ駆動コードや、pm_runtime_putによる上流ドライバーの呼び込み停止。 シンタックス:

```text
static int xxxx_runtime_suspend(struct device *dev)
```

パラメーター:

| パラメータ | 説明 | インフォメーション |
| --- | --- | --- |
| *開発 | デバイス構造へのポインター | 入力 |

値を返す:

| 戻り値 | 説明 |
| --- | --- |
| 0 | 成功 |
| ノンゼロ | 失敗 |

##### 3.2.2.9 xxxx_set_ctrl {#3229-xxxx_set_ctrl}

説明: V4L2 制御値を設定します。 V4L2 制御コマンドのコールバックを登録します。アプリケーションパラメータの変更でセンサーを構成します。 3.2.1.6節で説明したように制御を実装し、v4l2_ctrl_opsを指示します。 シンタックス:

```text
static int xxxx_set_ctrl(struct v4l2_ctrl *ctrl)
```

パラメーター:

| パラメータ | 説明 | インフォメーション |
| --- | --- | --- |
| *Ctrl | 点数:v4l2_ctrl構造 | 入力 |

値を返す:

| 戻り値 | 説明 |
| --- | --- |
| 0 | 成功 |
| ノンゼロ | 失敗 |

##### 3.2.2.10 xxx_enum_frame_interval {#32210-xxx_enum_frame_interval}

説明:静的構造の解像度からサポートされているセンサーフレーム間隔を列挙する xxx_mode 変数。 一般的には限られた使用です。実際のフレームレート調整は、vblankを使用します。 シンタックス:

```text
static int xxxx_enum_frame_interval(struct v4l2_subdev *sd,
                                    struct v4l2_subdev_pad_config *cfg,
                                    struct v4l2_subdev_frame_interval_enum *fie)
```

パラメーター:

| パラメータ | 説明 | インフォメーション |
| --- | --- | --- |
| *SD | デバイスインスタンス | 入力 |
| *cfg | パッド構成 | 入力 |
| *フィー | フレーム内臓パラメータ | 出力 |

値を返す:

| 戻り値 | 説明 |
| --- | --- |
| 0 | 成功 |
| ノンゼロ | 失敗 |

注意: カーネル6.1は、v4l2_subdev_pad_config *cfgをv4l2_subdev_state * sd_stateに置き換えます。

##### 3.2.2.11 xxxx_g_mbus_config {#32211-xxxx_g_mbus_config}

説明: サポートされたバス構成を取得します。 バスタイプには、並列、MIPI、LVDSが搭載されています。BT601/BT656/BT1120とMIPIにはDPHY/CPHYが含まれています。 コントローラーは、現在のセンサーバスパラメータを読み込んでキャプチャモードを判定します。 複数のMIPIモードのセンサーでは、アクティブモードのパラメータをレポートします。 シンタックス:

```text
static int xxxx_g_m bus_config(struct v4l2_subdev *sd,
                                struct v4l2_m bus_config *config)
```

パラメーター:

| パラメータ | 説明 | インフォメーション |
| --- | --- | --- |
| *構成 | バス構成 | 出力 c (ソースのスペル) |

値を返す:

| パラメータ | 説明 | インフォメーション |
| --- | --- | --- |
| *構成 | バス構成 | 出力 |

##### 3.2.2.12 xxxx_get_selection {#32212-xxxx_get_selection}

説明: 作物の構成。 ISP入力幅は16と8に合わせなければなりません。 この機能をクロップセンサー出力に実装し、ISP入力前の非標準解像度を揃えたり使用したりします。 シンタックス:

```text
static int xxxx_get_selection(struct v4l2_subdev *sd,
                             struct v4l2_subdev_pad_config *cfg,
                             struct v4l2_subdev_selection *sel)
```

パラメーター:

| パラメータ | 説明 | インフォメーション |
| --- | --- | --- |
| *SD | デバイスインスタンス | 入力 |
| *cfg | パッド構成 | 入力 |
| *セル | 作物のパラメーター | 出力 |

値を返す:

| 戻り値 | 説明 |
| --- | --- |
| 0 | 成功 |
| ノンゼロ | 失敗 |

注意: カーネル6.1は、v4l2_subdev_pad_config *cfgをv4l2_subdev_state * sd_stateに置き換えます。

##### 3.2.2.13 xxxx_ioctl {#32213-xxxx_ioctl}

説明: プライベート ioctl コマンドを実行します。 シンタックス:

```text
static long xxxx_ioctl(struct v4l2_subdev *sd, unsigned int cmd, void *arg)
```

パラメーター:

| パラメータ | 説明 | インフォメーション |
| --- | --- | --- |
| *SD | デバイスインスタンス | 入力 |
| cmd | プライベートコマンド値(source: 命名値) | 入力 |
| * ラグ | 渡された変数 | 入力/出力 |

値を返す:

| 戻り値 | 説明 |
| --- | --- |
| 0 | 成功 |
| ノンゼロ |  |

### 3.3 ドライバーポートング手順 {#33-driver-porting-procedure}

#### 3.3.1標準的なI2Cの補助ドライバー {#331-standard-i2c-subdevice-driver}

1. これらのstruct i2c_driverメンバーを実行します。: struct driver.name、struct driver.pm、struct driver.of_match_table、プローブと削除。 カーネル 5.10 と 6.1 の戻り値の違いに注意して下さい。

2. プローブの実装:主にDTSを解析することでCISリソースを取得。 RK のプライベートリソースは、ロックチップ、カメラモジュール XXX 名を使用し、ユーザースペース camera_engine に渡して、マッチング IQ パラメータを選択します。 RK リファレンス ドライバーは、通常、これらの CIS リソースを定義します。

| メンバー | 説明 |
| --- | --- |
| CIS の参照の時計 | 独立した水晶のために資源は必要ありません。 RK 参照の設計は一般に得られるべき xvclk と示される AP の出力クロックを使用します。 |
| CISコントロールGPIO | 例えばResst(source スペル)とPowerdownピン。 |
| CIS の電力資源 | gpioやレギュレータなど、ソフトウェアのパワーコントロールリソースマッチングハードウェアを取得。 |

リソースを取得した後、CISデバイスIDを読み取り、ハードウェアの検証をお勧めしますが、オプションです。 CIS V4L2 デバイスとメディアのエンティティティティティティティを初期化します。 サブデバイスにv4l2_i2c_subdev_initを使用します。 RK は、ユーザースペース rk_aiq 露出制御用の専用のサブデベロッパーデバイスノードが必要です。 media_entity_init でメディアのエンティティティティティティを初期化します。

#### 3.3.2 V4L2補助ドライバー {#332-v4l2-subdevice-driver}

主に3人のメンバーを実装しています。

```text
struct v4l2_subdev_core_ops
struct v4l2_subdev_video_ops
struct v4l2_subdev_pad_ops
```

1. v4l2_subdev_core_ops を指示するコールバックを実行します。 s_powerはセンサーをオン/オフ動力にします。 長いレジスタ配列では、一般的なレジスタを分離し、電源を入れた後にプログラムします。 s_stream は、解像度固有のレジスタだけを設定して、速度切り替えを行います。 また、.compat_ioctl32 と .ioctl を実行します。 ioctl は RK のプライベートコントロールを提供しています。

| メンバー | 説明 |
| --- | --- |
| RKMODULE_GET_MODULE_INFO | DTS モジュール情報(例:モジュール名、camera_engine)を渡すとマッチングできます。 |
| RKMODULE_AWB_CFG | モジュールOTPによって、camera_engineは典型的なモジュールAWBの口径測定を渡します。 CIS ドライバーは、CIS MWB の現在のモジュール AWB 校正と計算 R/B 利益を比較します。 |
| RKMODULE_LSC_CFG | OTP が有効になっていると、camera_engine は LSC の口径測定の適用を可能にします。 |
| PREISP_CMD_SET_HDRAE_EXP | HDR 露出設定 |
| RKMODULE_SET_HDR_CFG | HDR/normal を切り替える。ドライバーは設定セットを両方サポートする。 |
| RKMODULE_GET_HDR_CFG | 現在のHDRモードを取得する |
| RKMODULE_SET_CONVERSION_GAIN | 線形変換の利益、例えば imx347/os04a10 を置いて下さい。 高コンバージョンのゲインにより、低照度SNRが向上 センサーサポートなしで任意。 |
| RKMODULE_SET_QUICK_STREAM | ストリームのオン/オフは異常なリセット、同期マルチカメラの起動(同期メカニズムを参照)、高速ブートとAOVを登録します。 |
| RKMODULE_GET_CHANNEL_INFO | チャンネル情報を入手する。 デフォルト vicap id0-id3 のマップを vc0–vc3 に表示し、SPD/EBD の取得をカスタマイズします。 RK3588の前に、get_fmtはチャンネルをまだ取ります。 |
| RKMODULE_GET_SYNC_MODE, RKMODULE_SET_SYNC_MODE | 同期モードの取得/設定; 多カメラ同期を参照してください。 |

2. v4l2_subdev_core_ops(ソースリファレンス)を指示し、次のコールバックを実行します。

| メンバー | 説明 |
| --- | --- |
| .s_stream | ストリーミングを開始/停止します。. 連続した MIPI CLK で、このコールバック内で起動します。初期起動では MIPI LP の状態を検出しないようにします。 |
| .g_frame_interval | フレーム間隔/フレーム率の取得 |
| .g_mbus_config | バスの設定を取得します。 複数のレーンカウントまたはHDRでは、アクティブセンサーモードのMIPI設定を報告します。 |

3. v4l2_subdev_pad_ops を指示し、これらのコールバックを実行します。

| メンバー | 説明 |
| --- | --- |
| .enum_mbus_code | サポートされているフォーマットを列挙する。 xxxx_enum_mbus_code を参照してください。 |
| .enum_frame_size | 解像度を列挙する。 xxxx_enum_frame_sizes を参照してください。 |
| .get_fmt | 必須: RKISPは、CISの出力フォーマットをここで読みます。 ベイヤの生、SoC YUV、BWの生のMEDIA_BUS_FMTを参照してください。 フィールド出力用のv4l2_mbus_framefmtを指示します。 xxxx_get_fmtの実装。 |
| .set_fmt | 必須:CISのフォーマット/解像度、xxxx_set_fmtを設定。 |
| .enum_frame_interval | 解像度を含むフレーム間隔を列挙する。 xxx_enum_frame_interval。 |
| .get_selection | 作物:ISPの幅は、16、高さto8に整列しました。 xxxx_get_selection。 |

4. v4l2_ctrl_ops を指示し、これらのコールバックを実行します。

| メンバー | 説明 |
| --- | --- |
| .s_ctrl | RKISP ドライバーと camera_engine は、CIS の露出を制御するために異なるコマンドを使用します。 |

下記のIDは、情報を提供し、標準的な整数メニューコントロールとして実装されます。

| メンバー | 説明 |
| --- | --- |
| V4L2_CID_LINK_FREQ | CIS V4L2 コントロールリストの標準的な定義を参照してください。 RKISP は MIPI バス周波数を得るためにそれを使用します。 |
| V4L2_CID_PIXEL_RATE | ミラー: pixel_rate = link_freq * 2 * nr_of_lanes/bits_per_sample |
| V4L2_CID_HBLANK | CIS V4L2 コントロール標準定義を参照してください。 |
| V4L2_CID_VBLANK | CIS V4L2 コントロール標準定義を参照してください。 |

RK camera_engineは、これらのコマンドで必要な露出計算情報を取得します。 関連式:

line_time = HTS / PIXEL_RATE;

```text
PIXEL_RATE = HTS * VTS * FPS
```

HTS = sensor_width_out + HBLANK;

```text
VTS = sensor_height_out + VBLANK;
```

次のIDは、RK camera_engineがCISを構成する制御です。

| メンバー | 説明 |
| --- | --- |
| V4L2_CID_VBLANK | フレームレートと最大露出時間でVBLANKを調整します。 |
| V4L2_CID_EXPOSURE | 露出線の露光時間を設定します。 |
| V4L2_CID_ANALOGUE_GAIN | 露出の利益を置きて下さい;実際に総利益=アナログの利益*デジタル利益、獲得登録単位で。 |
| V4L2_CID_HFLIP | 横ミラー; ISP はミラーリング、使用センサーを欠きます。 |
| V4L2_CID_VFLIP | 縦ミラー; ISP はミラーリング、使用センサーを欠きます。 |
| V4L2_CID_TEST_PATTERN | 必要に応じてデバッグ用のオプションテストパターン。 |

5. HDR のドライバーの条件。 リニア露出/gainは標準V4L2制御を使用します。 HDR は、PREISP_CMD_SET_HDRAE_EXP を経由してパラメータを渡します。 V4L2_CID_EXPOSURE と V4L2_CID_ANALOGUE_GAIN は使用していません。 プライベートコマンドは、パラメータをキャッシュする必要があります。 start_stream が初期化配列を書き、初期の露出を上書きしてデフォルトを上書きし、最初のフレームは露出設定と AE のコンバージに素早くマッチします。 初期化配列にストリームエンザブルレジスタは含まれていません。start_stream が返す前に、同じ最初のフレームの一貫性を保ちます。 HDRセンサーは、センサー/コントローラHDR/LINEARの相互作用と正しいモード切り替えのためのRKMODULE_SET_HDR_CFG / RKMODULE_GET_HDR_CFGを実装しなければなりません。

### 3.4 Makefile の変更 {#34-makefile-changes}

カーネル/ドライバ/メディア/i2c/Makefile で新しいセンサーのコンパイルを追加します。 SC200AIの例:

```text
......
obj-$(CONFIG_VIDEO_SC200AI) += sc200ai.o
......
```

製造業のグループエントリーと、センサー名をアルファベット順にソートします。

### 3.5 Kconfigの変更 {#35-kconfig-changes}

カーネル/ドライバ/media/i2c/Kconfig で新しいセンサーの構成と説明を追加します。 SC200AIの例:

```text
config VIDEO_SC200AI
    tristate "SmartSens SC200AI sensor support"
    depends on I2C && VIDEO_V4L2
    select MEDIA_CONTROLLER
    select VIDEO_V4L2_SUBDEV_API
    select V4L2_FWNODE
    help
      This is a Video4Linux2 sensor driver for the SmartSens
      SC200AI camera.
```

製造業のグループエントリーと、センサー名をアルファベット順にソートします。

## 4. . 速いブート {#4-fast-boot}

### 4.1 コンセプト {#41-concept}

センサーの速いブートは高速開始、低遅延および実時間システムのための有効なイメージの出力にパワーアップ、初期化および時間を最小限に抑えます。 組み込み、コンシューマー、自動車、および産業用システムでは、&lt;100ms/300ms、省電力からの急なウェイクアップ、クイックマルチカメラの切り替え/同期起動、またはリアルタイムコール/監視など、即時にキャプチャが必要な場合があります。 従来の起動は、ミリ秒または1秒以上かかることがあります。

1. パワーアップ

2. 内部PLL/クロック安定化

3. 初期化の登録

4. アナログ回路安定化

5. ライン/フレームのタイミングを確立して下さい

6. 有効なフレームを最初にして下さい。 速いブートは内部シーケンシングを最適化し、不要な初期化やプレコンフィグキーレジスタをスキップして、有効な出力を早く到達します。 典型的な起動時間比較:

| ブートモード | 典型的な画像の時間 | 利用条件 |
| --- | --- | --- |
| ノーマルブート | 300ms ~ 1000ms | 厳密な起動のタイミングのない通常の適用 |
| 速いブート | 10ms ~ 200ms | クイックキャプチャ、リアルタイムプレビュー、低レイテンシ |
| スタンバイから低電力のウェイクアップ | 10ms ~ 50ms | 速いブートとの力の節約、よりよいからの速い回復 |

RK RV1103、RV1103B/RV1106B、RV1126Bおよび関連ホストは高性能RISC-V MCUの中心を含んでいます。 ISP AE/AWB の部分は、ARM カメラ/ISP の初期化および急速なイメージの convergence を援助します。 パワーアップ後のLinuxブートは、MCUが並列AEをコンバージし、昼/夜モードを決定します。 カーネルISPドライバーが登録すると、センサーはMCUのコンパクティング露出と画像パラメータを使用しており、大抵のコンバージド品質で有効な最初のフレームを生成します。 基本的な流れ:

![中国語のソース技術的な図](/assets/localized/figures/en/e5dc69166c87849421fd.webp)

MCU は急速なイメージの convergence を伴います:

![中国語のソース技術的な図](/assets/localized/figures/en/a24e3a152f92e27a7717.webp)

ARM段流出力の流れ:

![中国語のソース技術的な図](/assets/localized/figures/en/864bf4211554cc1c5b99.webp)

### 4.2 ドライバーの変更 {#42-driver-changes}

#### 4.2.1 カーネルドライバ {#421-kernel-driver}

1. これらの2つのヘッダーを含んで下さい:

```text
#include "../platform/rockchip/isp/rkisp_tb_helper.h"
#include "cam-tb-setup.h"
```

2. is_thunderbootをセンサー装置構造に付け加え、高速ブートモードを特定します。

```text
struct sc200ai {
    ......
    bool            is_thunderboot;
    ......
};
```

プローブでは、CONFIG_VIDEO_ROCKCHIP_THUNDER_BOOT_ISP をチェックします。 カーネルで有効化すると、is_thunderbootは真になります。

```text
sc200ai->is_thunderboot = IS_ENABLED(CONFIG_VIDEO_ROCKCHIP_THUNDER_BOOT_ISP);
```

3. ストリームスタート/ストップインターフェイス

```text
static int __sc200ai_start_stream(struct sc200ai *sc200ai)
{
    int ret = 0;
    ......
    if (!sc200ai->is_thunderboot) { //⾮快启，写⼊完整寄存器配置
        ret = sc200ai_write_array(sc200ai->client, sc200ai->cur_mode->reg_list);
        if (ret)
            return ret;
        ......
    }

    if (sc200ai->sync_mode == NO_SYNC_MODE)//否则，配置起流
        ret |= sc200ai_write_reg(sc200ai->client, SC200AI_REG_CTRL_MODE,
                     SC200AI_REG_VALUE_08BIT, SC200AI_MODE_STREAMING);
    return ret;
}

static int __sc200ai_stop_stream(struct sc200ai *sc200ai)
{
    int ret = 0;
    sc200ai->has_init_exp = false;

    if (sc200ai->is_thunderboot) {
        sc200ai->is_first_streamoff = true;
        pm_runtime_put(&sc200ai->client->dev);
    }
    ......

    ret |= sc200ai_write_reg(sc200ai->client, SC200AI_REG_CTRL_MODE,
                 SC200AI_REG_VALUE_08BIT, SC200AI_MODE_SW_STANDBY);
    return ret;
}
```

#### 4.2.2 MCUのドライバー {#422-mcu-driver}

カメラドライバーの移植を参照してください。

### 4.3 MCUの速いブート構成 {#43-mcu-fast-boot-configuration}

#### 4.3.1 ドライバーフレームワーク {#431-driver-framework}

以下のセクションでは、RK 上で MCU センサー駆動装置の開発例として SmartSens SC450AI を使用します。

##### 4.3.1.1 データ型 {#4311-data-types}

###### 4.3.1.1.1 は rk_camera_ops を指示します {#43111-struct-rk_camera_ops}

説明: struct rk_camera_ops はカメラデバイス操作インターフェイスを定義します。 定義:

```text
struct rk_camera_ops {
    ret_err_t (*init)(struct rk_camera_device *dev);  // 初始化相机设备
    ret_err_t (*open)(struct rk_camera_device *dev, rt_uint16_t oflag);  // 打开相机设备
    ret_err_t (*close)(struct rk_camera_device *dev);  // 关闭相机设备
    ret_err_t (*control)(struct rk_camera_device *dev, int cmd, void *args);  // 控制相机设备
};
```

会員:

| メンバー | 説明 |
| --- | --- |
| サインイン | デバイスを初期化 |
| 営業拠点 | デバイスを開く |
| 閉じる | デバイスを閉じる |
| コントロール | 制御装置 |

例:

```text
struct rk_camera_ops rk_sc450ai_ops =
{
    rk_sc450ai_init,
    rk_sc450ai_open,
    NULL,
    rk_sc450ai_control
};
```

###### 4.3.1.1.2 は xxx_mode を指示します {#43112-struct-xxx_mode}

説明:サポートされているセンサーモードに関する情報、必要に応じてメンバーを追加します。 定義:

```text
struct xxxx_mode
{
    struct v4l2_fract max_fps;
    uint16_t bus_fmt;
    uint16_t width;
    uint16_t height;
    uint16_t hts_def;
    uint16_t vts_def;
    uint16_t exp_def;
    uint32_t xvclk;
    uint32_t link_freq;
#ifndef REG_LIST_CONVERSION_DEBUG
    const uint8_t *reg_list;
#else
    const struct sc450ai_sensor_reg *reg_list;
#endif
    const int reg_list_size;
    uint8_t hdr_mode;
} __attribute__((__packed__));
```

会員:

| メンバー | 説明 |
| --- | --- |
| .max_fps | フレームレート:デノミネーター/数値 = fps |
| .bus_fmt | センサー出力フォーマット |
| .width | アクティブ幅;現在のセンサーの出力幅に一致しなければなりません。 |
| .高さ | アクティブ高さ;現在のセンサーの出力高さに一致しなければなりません。 |
| .hts_def | デフォルト HTS = アクティブ幅 + HBLANK |
| .vts_def | デフォルトVTS = アクティブ高さ+ VBLANK |
| .exp_def | デフォルトの露出時間 |
| .xvclkの特長 | 外部センサークロック/MCLK |
| .link_freq | MHzのMIPI_DPHYの見本抽出の頻度、MIPI率半分 |
| *reg_list | 登録リスト |
| .reg_list_size | 配列サイズを登録する |
| .hdr_mode | リニア、2フレームHDRまたは3フレームHDRモード |

例:

```text
static const struct sc450ai_mode supported_modes_4lane[] =
{
    {
        .bus_fmt = MEDIA_BUS_FMT_SBGGR10_1X10,
        .width = 1344,
        .height = 760,
        .max_fps = {
            .numerator = 10000,
            .denominator = 1200000,
        },
        .exp_def = 0x80,
        .hts_def = 0x03a8,
        .vts_def = 0x030c,
        .xvclk = 27000000,
        .link_freq = 360000000,
        .reg_list = g_sc450ai_1344x760_4lane_120fps_reg_table,
        .reg_list_size = ARRAY_SIZE(g_sc450ai_1344x760_4lane_120fps_reg_table),
        .hdr_mode = NO_HDR,
    },
    {/* */}，
}
```

###### 4.3.1.1.3 は xxx_dev を指示します {#43113-struct-xxx_dev}

説明:構成、状態および操作機能のポインターを含む主要なカメラ装置の構造。 rk_xxx_init で構成される。 定義:

```text
struct xxx_dev
{
    struct rk_camera_device parent;
    char name[RK_CAMERA_DEVICE_NAME_SIZE];
    uint8_t time_valid_delay;
    uint8_t gain_valid_delay;
    char i2c_name[RK_CAMERA_I2C_NAME_SIZE];
    struct rt_i2c_bus_device *i2c_bus;
    uint8_t i2c_addr;
    uint8_t flip;
    struct rt_mutex mutex_lock;
    struct rk_camera_exp_val init_exp;
    uint8_t modes_num;
    const struct sc450ai_mode *supported_modes;
    const struct sc450ai_mode *cur_mode;
    const struct sc450ai_mode *pdst_mode;
    struct sc450ai_mode dst_mode;
    bool has_init_exp;
    bool streaming;
};
```

会員:

| メンバー | 説明 |
| --- | --- |
| チャリティー | カメラの親装置 |
| 名称[RK_CAMERA_DEVICE_NAME_SIZE] | カメラ名 |
| time_valid_delay | 露出時間はフレームN + time_valid_delayで効果をもたらします |
| gain_valid_delay | フレームN + gain_valid_delayで利益は効果を取ります |
| i2c_name[RK_CAMERA_I2C_NAME_SIZE] | I2C バス名 |
| *i2c_bus | I2Cバス装置 |
| i2c_addr | I2Cアドレス |
| フリップ | フリップ/ミラーの設定 |
| mutex_lock | ミューテックス |
| init_exp | 初期暴露 |
| modes_num | 初期化設定カウント |
| *supported_modes | レーンカウントに対応するモードリスト //todo(source) |
| *cur_mode | 現在のモードパラメータ |
| *dst_mode | ターゲットモードパラメータ |
| has_init_exp | 初期の露出がセットされているかどうか |
| ストリーミング | デバイスがストリーミングされているかどうか |

##### 4.3.1.2 APIsの仕様 {#4312-apis}

###### 4.3.1.2.1 rk_xxx_control {#43121-rk_xxx_control}

説明: アプリケーション/ISP からデバイス制御コマンドを受信する汎用制御インタフェース。 シンタックス:

```text
ret_err_t rk_sc450ai_control(struct rk_camera_device *dev,
                             dt_cmd_t cmd,
                             void *args);
```

パラメーター:

| パラメータ | 説明 | インフォメーション |
| --- | --- | --- |
| *開発 | カメラ装置記述子 | 入力 |
| cmd | カメラ制御コマンド | 入力 |
| *アーグ | コマンド引数 | 入力 |

値を返す:

| 戻り値 | 説明 |
| --- | --- |
| 0 | 成功 |
| ノンゼロ | 失敗 |

例:

```text
ret_err_t rk_sc450ai_control(struct rk_camera_device *dev,
                             dt_cmd_t cmd,
                             void *args)
{
    ...
    switch (cmd)
    {
    case RK_DEVICE_CTRL_DEVICE_INIT:
    {
        ret = rk_sc450ai_init(dev);
    }
    break;
    ...
    default:
        sc450ai_dbg("exit CMD %d\n", cmd);
        break;
    }

    return ret;
}
```

###### 4.3.1.2.2 rk_xxx_init {#43122-rk_xxx_init}

説明: コントローラーは、キャプチャモードを決定するために、このインターフェイスを介して現在のカメラバスパラメータを取得します。 シンタックス:

```text
ret_err_t rk_xxx_init(struct rk_camera_device *dev);
```

パラメーター:

| パラメータ | 説明 | インフォメーション |
| --- | --- | --- |
| *開発 | カメラ装置記述子 | 入力 |

値を返す:

| 戻り値 | 説明 |
| --- | --- |
| 0 | 成功 |
| ノンゼロ | 失敗 |

###### 4.3.1.2.3 xxx_stream_on {#43123-xxx_stream_on}

説明:プログラムカメラの初期化レジスタ。RT_USING_CAM_STREAM_ON_LATEは、ストリーミングを早期に有効化するかどうかを決定します。 シンタックス:

```text
static void xxx_stream_on(struct xxx_dev *dev);
```

パラメーター:

| パラメータ | 説明 | インフォメーション |
| --- | --- | --- |
| *開発 | カメラ装置記述子 | 入力 |

値を返す:

| 戻り値 | 説明 |
| --- | --- |
| 0 | 成功 |
| ノンゼロ | 失敗 |

###### 4.3.1.2.4 xxx_stream_off {#43124-xxx_stream_off}

説明:カメラのストリーミングを停止します。 シンタックス:

```text
static void xxx_stream_off(struct xxx_dev *dev);
```

パラメーター:

| パラメータ | 説明 | インフォメーション |
| --- | --- | --- |
| *開発 | カメラ装置記述子 | 入力 |

値を返す:

| 戻り値 | 説明 |
| --- | --- |
| 0 | 成功 |
| ノンゼロ | 失敗 |

###### 4.3.1.2.5 rk_xxx_get_expinf {#43125-rk_xxx_get_expinf}

説明:カメラの露出情報を取得します。 シンタックス:

```text
static ret_err_t rk_xxx_get_expinf(struct xxx_dev *dev, struct rk_camera_exp_info *exp);
```

パラメーター:

| パラメータ | 説明 | インフォメーション |
| --- | --- | --- |
| *開発 | カメラ装置記述子 | 入力 |
| * exp(予定) | カメラの露出変数 | 出力 |

値を返す:

| 戻り値 | 説明 |
| --- | --- |
| 0 | 成功 |
| ノンゼロ | 失敗 |

###### 4.3.1.2.6 rk_xxx_set_expval {#43126-rk_xxx_set_expval}

説明:カメラの露出時間を設定し、利益を得る。 シンタックス:

```text
static ret_err_t rk_xxx_set_expval(struct xxx_dev *dev, struct rk_camera_exp_val *exp);
```

パラメーター:

| パラメータ | 説明 | インフォメーション |
| --- | --- | --- |
| *開発 | カメラ装置記述子 | 入力 |
| * exp(予定) | カメラの露出変数 | 入力 |

値を返す:

| 戻り値 | 説明 |
| --- | --- |
| 0 | 成功 |
| ノンゼロ | 失敗 |

###### 4.3.1.2.7 rk_xxx_set_vts {#43127-rk_xxx_set_vts}

説明:カメラVTSを設定。 シンタックス:

```text
static ret_err_t rk_xxx_set_vts(struct xxx_dev *dev, uint32_t dst_vts);
```

パラメーター:

| パラメータ | 説明 | インフォメーション |
| --- | --- | --- |
| *開発 | カメラ装置記述子 | 入力 |
| dst_vts | ターゲットVTS | 入力 |

値を返す:

| 戻り値 | 説明 |
| --- | --- |
| 0 | 成功 |
| ノンゼロ | 失敗 |

###### 4.3.1.2.8 rk_xxx_get_intput_fmt {#43128-rk_xxx_get_intput_fmt}

説明: 現在のカメラ出力フォーマットを取得します。 xxx_modeを指示すると、複数の解像度を保持することができます。初期化は1を選択します。 set_intput_fmtスイッチを切った後、get_intput_fmtはアクティブフォーマットを確認します。 シンタックス:

```text
static ret_err_t rk_xxx_get_intput_fmt(struct xxx_dev *dev, struct rk_camera_mbus_framefmt
*mbus_fmt);
```

パラメーター:

| パラメータ | 説明 | インフォメーション |
| --- | --- | --- |
| *開発 | カメラ装置記述子 | 入力 |
| *mbus_fmt | カメラ出力フォーマット | 出力 |

値を返す:

| 戻り値 | 説明 |
| --- | --- |
| 0 | 成功 |
| ノンゼロ | 失敗 |

###### 4.3.1.2.9 rk_xxx_set_intput_fmt {#43129-rk_xxx_set_intput_fmt}

説明:カメラ出力フォーマットとコントローラーキャプチャパラメータを設定します。 シンタックス:

```text
static ret_err_t rk_xxx_set_intput_fmt(struct xxx_dev *dev, struct rk_camera_mbus_framefmt
*mbus_fmt);
```

パラメーター:

| パラメータ | 説明 | インフォメーション |
| --- | --- | --- |
| *開発 | カメラ装置記述子 | 入力 |
| *mbus_fmt | カメラ出力フォーマット | 入力 |

値を返す:

| 戻り値 | 説明 |
| --- | --- |
| 0 | 成功 |
| ノンゼロ | 失敗 |

###### 4.3.1.2.10 rk_xxx_match_dst_config {#431210-rk_xxx_match_dst_config}

説明:ターゲット解像度/出力フォーマットの横断supported_modes。 フレームレートが削減され、ターゲットVTSを調整するかどうかを確認してください。 シンタックス:

```text
static ret_err_t rk_xxx_match_dst_config(struct xxx_dev *dev, struct rk_camera_dst_config
*dst_config);
```

パラメーター:

| パラメータ | 説明 | インフォメーション |
| --- | --- | --- |
| *開発 | カメラ装置記述子 | 入力 |
| *dst_config | ターゲット出力形式 | 入力 |

値を返す:

| 戻り値 | 説明 |
| --- | --- |
| 0 | 成功 |
| ノンゼロ | 失敗 |

###### 4.3.1.2.11 rk_xxx_set_flip_mirror {#431211-rk_xxx_set_flip_mirror}

説明:セットカメラフリップ/ミラー。 シンタックス:

```text
static ret_err_t rk_xxx_set_flip_mirror(struct xxx_dev *dev, uint32_t flip)
```

パラメーター:

| パラメータ | 説明 | インフォメーション |
| --- | --- | --- |
| *開発 | カメラ装置記述子 | 入力 |
| フリップ | 0：どちらも無効、1：上下反転のみ、2：左右反転のみ、3：両方を有効 | 入力 |

値を返す:

| 戻り値 | 説明 |
| --- | --- |
| 0 | 成功 |
| ノンゼロ | 失敗 |

###### 4.3.1.2.12 xxx_stream_on_late {#431212-xxx_stream_on_late}

説明:初期露出、ミラー、フリップを設定し、カメラのストリーミングを開始します。 シンタックス:

```text
static void xxx_stream_on_late(struct xxx_dev *dev);
```

パラメーター:

| パラメータ | 説明 | インフォメーション |
| --- | --- | --- |
| *開発 | カメラ装置記述子 | 入力 |

値を返す:

| 戻り値 | 説明 |
| --- | --- |
| 0 | 成功 |
| ノンゼロ | 失敗 |

###### 4.3.1.2.13 xxx_quick_stream {#431213-xxx_quick_stream}

説明: 有効/無効なカメラのストリーミング. シンタックス:

```text
static void xxx_quick_stream(struct xxx_dev *dev, int on);
```

パラメーター:

| パラメータ | 説明 | インフォメーション |
| --- | --- | --- |
| *開発 | カメラ装置記述子 | 入力 |
| に | 1: ストリーム出力を開始します。 0: 停止 | 入力 |

値を返す:

| 戻り値 | 説明 |
| --- | --- |
| 0 | 成功 |
| ノンゼロ | 失敗 |

###### 4.3.1.2.14 rk_camera_xxx_init {#431214-rk_camera_xxx_init}

説明: センサー I2C デバイスを登録します。, そのデータシートのパワーアップシーケンスに従って. シンタックス:

```text
int rk_xxx_check_sensor_id(struct xxx_dev *dev)
```

パラメーター:

| パラメータ | 説明 | インフォメーション |
| --- | --- | --- |
| *開発 | カメラ装置記述子 | 入力 |

値を返す:

| 戻り値 | 説明 |
| --- | --- |
| 0 | 成功 |
| ノンゼロ | 失敗 |

#### 4.3.2 カメラドライバを移植する {#432-porting-the-camera-driver}

rt-thread/bsp/rockchip/camera/ または同じメーカーの近くのモデルに、新しいドライバーを同等に指定するセンサーに基づいて下さい。

##### 4.3.2.1 ビルドオプションの追加 {#4321-add-build-options}

これらはrt-thread/bsp/rockchip/common/drivers/Kconfig に追加します。

```text
@@ -506,6 +506,8 @@ menu "supported camera"
        bool "Enable GC2053"
    config RT_USING_F37
        bool "Enable F37"
    config RT_USING_SC230AI
        bool "Enable SC230AI"
+   config RT_USING_SC450AI
+       bool "Enable SC450AI"
    config RT_USING_SC850SL
        bool "Enable SC850SL"
```

##### 4.3.2.2 レジスタシーケンス変換 {#4322-register-sequence-conversion}

連続I2C書き込みで初期化した高速ブートMCUセンサードライバ。 ベンダーのシーケンスは、一般的に非連続であり、スクリプトによってドライバーの連続書き込み形式に変換する必要があります。

###### 4.3.2.2.1 変換手順 {#43221-conversion-steps}

1. &lt;sdk&gt;/sysdrv/source/mcu/project/scripts/camera_reg_convert/reg.txt に従って初期化のシーケンスをフォーマットして下さい。

2. &lt;sdk&gt;/sysdrv/source/mcu/project/scripts/camera_reg_convert/reg.txtの内容を順序で取り替えて下さい。

3. このコマンドで変換します。

```text
cd <sdk>/sysdrv/source/mcu/project/scripts/camera_reg_convert/
python2 reg_conver.py
```

4. 変換された出力を対応するセンサードライバーレジスタシーケンス上にコピーします。 事例:

```text
/*
 * Xclk 27Mhz
 * max_framerate 30fps
 * mipi_datarate per lane 720Mbps, 4lane
 * full resolution
 */
static const uint8_t g_sc450ai_2688x1520_4lane_30fps_reg_table[] =
{
    0x3, 0x01, 0x00, 0x00,
    0x3, 0x36, 0xe9, 0x80,
    0x3, 0x36, 0xf9, 0x80,
    0x3, 0x30, 0x1c, 0x78,
    0x3, 0x30, 0x1f, 0x01,
    0x3, 0x30, 0x2e, 0x00,
    0xa, 0x32, 0x08, 0x0a, 0x80, 0x05, 0xf0, 0x02, 0xee, 0x06, 0x18,
    0x4, 0x32, 0x14, 0x11, 0x11,
    0x8,
};
```

連続書き込み形式: 列 1 は書き込みあたりの I2C の バイト数です。列 2～3 はレジスタアドレスです。列 4–n は連続登録値です。 最後の行は、合計 I2C 書き込み数を与えます。 連続してストリーミングを有効にしないでください。xxx_stream_on_lateで個別に有効にします。

##### 4.3.2.3 基本機能 {#4323-basic-functions}

rk_xxx_control のすべての制御を含むすべての rk_camera_ops 機能を実行し、rk_camera_xxx_init を実行します。

#### 4.3.3 MCUボード構成 {#433-mcu-board-configuration}

##### 4.3.3.1 CIS(CMOSイメージセンサー)登録 {#4331-cis-cmos-image-sensor-registration}

###### 4.3.3.1.1 は gpio_desc を指示します {#43311-struct-gpio_desc}

定義:

```text
struct gpio_desc
{
    uint32_t gpio_pin;
    struct GPIO_REG *gpio_group;
};
```

###### 4.3.3.1.2 camera_board_desc {#43312-camera_board_desc}

説明: ボードハードウェアに関連付けられているセンサー構成。 定義:

```text
struct camera_board_desc
{
    struct gpio_desc rst_gpio;
    struct gpio_desc pwdn_gpio;
    struct gpio_desc pwren_gpio;
    eCLOCK_Name mclk_id;
    uint32_t mclk_out_gate_id;
    char isp_subdev_name[RK_CAMERA_DEVICE_NAME_SIZE];
    char i2c_bus[RK_CAMERA_I2C_NAME_SIZE];
    uint8_t i2c_addr;
    uint8_t time_valid_delay;
    uint8_t gain_valid_delay;
    uint8_t mode_id;
    uint32_t width;
    uint32_t height;
    uint32_t pixelcode;
    uint32_t maxfps;
    uint32_t lanes;
    uint32_t hdr_mode;
    uint32_t dst_width;
    uint32_t dst_height;
    uint32_t dst_pixelcode;
    uint32_t dst_maxfps;
    uint32_t dst_hdr_mode;
    bool rst_active;
    bool pwdn_active;
    bool pwren_active;
};
```

会員:

| メンバー | 説明 |
| --- | --- |
| rst_gpio | ハードウェアリセットピン。 gpio_desc に従う |
| pwdn_gpio | 低電力ピン; gpio_desc に従う |
| pwren_gpio | 電源オンピン。 gpio_desc に従う |
| mclk_id | 0 は mclk0 を選択します。1 は mclk1 を選択します。 |
| isp_subdev_name | 主なISPセンサー:RK_ISP_MAIN_SUBDEV_NAME;助け:RK_ISP_ASSIST_SUBDEV_NAME |
| i2c_bus | センサーI2Cバスを選択 |
| i2c_addr | 7ビットセンサーI2Cアドレス |
| time_valid_delay | 露出時間前のフレームは効果を取ります |
| gain_valid_delay | 利益が効果を取る前にフレーム |
| mode_id | camera.h に従ってセンサーの決断を選んで下さい |
| 幅 | MCUの小画像幅 |
| 高さ | MCUの小径の高さ |
| ピクセルコード | MCU の小画像のフォーマット |
| マックスfps | 最小限の画像初期化設定で最大FPS |
| レーン | センサーレーンカウント |
| hdr_mode | 小さな画像HDR (NO_HDR: 0 HDR_X2:5 HDR_X3: 6) |
| dst_width | MCUの大きい画像幅 |
| dst_height | MCUの大きい画像の高さ |
| dst_pixelcode | MCU の大きい画像フォーマット |
| dst_maxfps | 大規模な初期化設定全体で最大FPS |
| dst_hdr_mode | 大型HDR(NO_HDR:0 HDR_X2:5 HDR_X3:6) |
| rst_active | ハードウェアリセットのアクティブレベル |
| pwdn_active | 低電力のアクティブレベル |
| pwren_active | パワーオンアクティブレベル |

###### 4.3.3.1.3 cif_hw_config {#43313-cif_hw_config}

data_lanes:センサー車線の計算。 センサー/csi_dphy/csi_hostの関係:

| メインカメラ-DPHY配線 | dphy1.enable の特長 | dphy2.enable の特長 | csi_host_0.enableの特長 | csi_host_1.enableの特長 |
| --- | --- | --- | --- | --- |
| レーン0 &lt; - &gt; MIPI_CSI_RX_D0N/P | 1 | 0 | 1 | 0 |
| レーン1 &lt; - &gt; MIPI_CSI_RX_D1N/P | 1 | 0 | 1 | 0 |
| レーン2 &lt; - &gt; MIPI_CSI_RX_D2N/P | 0 | 1 | 0 | 1 |
| レーン3 &lt; - &gt; MIPI_CSI_RX_D3N/P | 0 | 1 | 0 | 1 |

###### 4.3.3.1.4 シングルカメラ登録 {#43314-single-camera-registration}

例:

```text
const struct camera_board_desc camera_sc450ai =
{
    .i2c_addr = 0x30,
    .rst_gpio =
    {
        .gpio_pin = GPIO_PIN_A7,
        .gpio_group = GPIO4,
    },
    .pwdn_gpio =
    {
        .gpio_pin = GPIO_PIN_A2,
        .gpio_group = GPIO4,
    },
    .time_valid_delay = 2,
    .gain_valid_delay = 2,
    .width = 1344,
    .height = 760,
    .maxfps = 120,
    .lanes = 4,
    .pixelcode = MEDIA_BUS_FMT_SBGGR10_1X10,
    .hdr_mode = NO_HDR,
    .dst_width = 2688,
    .dst_height = 1520,
    .dst_maxfps = 60,
    .dst_pixelcode = MEDIA_BUS_FMT_SBGGR10_1X10,
    .dst_hdr_mode = NO_HDR,
    .isp_subdev_name = RK_ISP_MAIN_SUBDEV_NAME,
    .i2c_bus = "i2c3",
    .rst_active = 0,
    .pwdn_active = 1,
    .mclk_id = CLK_MIPI0_OUT2IO,
    .mclk_out_gate_id = CLK_MIPI0_OUT2IO_GATE,
};
void cif_hw_config(void)
{
    struct dphy_board_desc *csi2_dphy = (struct dphy_board_desc *)&csi2_dphy_board;
    struct csi2_board_desc *csi_host_0 = (struct csi2_board_desc *)&csi2_host0_board;
    struct vicap_board_desc *vicap = (struct vicap_board_desc *)&vicap_board;
    csi2_dphy->enable = true;
    csi2_dphy->csi2_dphy1.enable = true;
    csi2_dphy->csi2_dphy1.csi_host_idx = 0;
    csi2_dphy->csi2_dphy1.isp_subdev_name = RK_ISP_MAIN_SUBDEV_NAME;

    csi_host_0->enable = true;

    vicap->enable = true;
}
```

#### 4.3.4 ボード構成の追加 {#434-add-a-board-configuration}

1. camera_board_desc と cif_hw_config を bsp/rockchip/xxx_mcu/board/xxx/board.c で実装します。 CIS登録について

2. スキーマチックに従って、bsp/rockchip/xxx_mcu/board/xxx/iomux.c の周辺 IOMUX 構成を追加します。

## 5. .. 新機能 {#5-new-features}

### 5.1 AOVの特長 {#51-aov}

AOV(ビデオの横)は、連続24時間低フレームレート録画のためにスリープ/スリープサイクルを使用します。 人工知能の検出、PIRまたはWi-Fiイベントは、通常のフレームレートに戻すことができます。

#### 5.1.1 シナリオ {#511-scenarios}

3つのシナリオ:リモートプレビュー、PIRイベントまたは人検出のための通常のフレームレート、録画/ネットワークを必要とする;十分なバッテリーでアイドルしながらAOV低フレームレート、メインストリームを記録し、Wi-Fi/4Gを生き続ける。 低電力ながら、低電力の持続性は、Wi-Fi / 4Gが生き生き残る間SOCをパワーダウンします。

![中国語のソース技術的な図](/assets/localized/figures/en/0eec9b0e9e4369e29905.webp)

#### 5.1.2 ワークフロー {#512-workflow}

![中国語のソース技術的な図](/assets/localized/figures/en/58f57044b8e4bf6bb629.webp)

#### 5.1.3 コンセプト {#513-concepts}

AOVは、センサースタンバイを使用し、低電力のスリープまたはリセットが可能です。 睡眠は画像データを停止し、電力を減らし、レジスタを保持します。 SC200AI には、スリープエントリーメソッドが2つあります。

1. PWDNを低く引きます。I2Cの読み込み/書き込みは使用できません。

2. ストリームコントロールレジスタに 0 を書きます。I2C は利用できます。 リセットモードは、画像データを停止し、電力を削減し、すべてのレジスタをリセットします。 SC200AI には 2 つのリセットエントリメソッドがあります。

1. 低いXSHUTDNを引っ張って下さい;I2Cは利用できません。

2. ソフトウェアリセットに1を書き込み、登録を有効にします。 150nsをリセットします。

##### 5.1.3.1 ハードウェアスタンバイ {#5131-hardware-standby}

ハードウェアスタンバイは、PWDNを低電力の睡眠に差し込むために引きます。 I2Cは読み書きできません。 SC200AI では、ロックチップ、カメラモジュールstb = &lt;1&gt; を DTS センサーノードに追加します。 値1は、ハードウェアによるサポートを可能にし、0はサポートされていないことを意味します。

```text
sc200ai: sc200ai@30 {
    compatible = "smartsens,sc200ai";
    status = "okay";
    reg = <0x30>;
    ...
    rockchip,camera-module-stb = <1>;
    port {
        sc200ai_out: endpoint {
            remote-endpoint = <&csi_dphy_input1>;
            data-lanes = <1 2>;
        };
    };
};
```

このプロパティをコピーして、sc200ai-&gt;standby_hwでサポートを保存します。 サポートされている場合、ioctl RKMODULE_SET_QUICK_STREAM は PWDN GPIO をストリーム状態に従って駆動します。 スリープ/スリープ/スリープ/スリープ/スリープ/スリープ/スリープ/スリープ/スリープ/スリープ/スリープ/スリープ/スリープ/スリープ/スリープ/スリープ/スリープ/スリープ/スリープ/スリープ/スリープ/スリープ/スリープ/スリープ/スリープ/スリープ/スリープ/スリープ/スリープ/スリープ/スリープ/スリープ/スリープ/スリープ/スリープ/スリープ/スリープ/スリープ/スリープ/スリープ/スリープ/スリープ/スリープ/スリープ/スリープ/スリープ/スリープ/スリープ/スリープ/スリープ/スリープ/スリープ/スリープ/スリープ/スリープ/スリープ/スリープ/スリープ/スリープ/スリープ/スリープ/スリープ/スリープ/スリープ/スリープ/スリープ/スリープ/スリープ/スリープ/スリープ/スリープ/スリープ/スリープ/スリープ/スリープ/スリープ/スリープ/スリープ/スリープ/スリープ/スリープ/スリープ/スリープ/スリープ/スリープ/スリープ/スリープ/スリープ/スリープ/スリープ/スリープ/スリープ/スリープ/スリープ/スリープ/スリープ/スリープ/スリープ/スリープ/スリープ/スリープ/スリープ/スリープ/スリープ/スリープ/スリープ/スリープ/スリープ/スリープ/スリープ/スリープ/スリープ/スリープ/スリープ/スリープ/スリープ/スリープ/スリープ/スリープ/スリープ/スリープ/スリープ/スリープ/スリープ/スリープ/スリープ/スリープ/スリープ/スリープ/スリープ/スリープ/スリープ/スリープ/スリープ/スリープ/スリープ/スリープ/スリープ/スリープ/スリープ/スリープ/スリープ/スリープ/スリープ/スリープ/スリープ/スリープ/スリープ/スリープ/スリープ/スリープ/スリープ/スリープ/スリープ/スリープ/スリープ/スリープ/スリープ/スリープ/スリープ/スリープ/スリープ/スリープ/スリープ/スリープ/スリープ/スリープ/スリープ/スリープ/スリープ/スリー ドライバーの参照:

ソースは「4.2.4 ドライバーの実装」、ハードウェアスタンバイのサンプルを参照します。

##### 5.1.3.2 ソフトウェアスタンバイ {#5132-software-standby}

ウェイクアップ後、ソフトウェアスタンバイは、完全なセンサーレジスタ構成を書き換えます。 センサー ioctl RKMODULE_SET_QUICK_STREAMでは、ストリームレジスタを直接設定します。 ソースは「4.2.4 ドライバーの実装」、ソフトウェアスタンバイのサンプルを参照します。

#### 5.1.4 ドライバーの実装 {#514-driver-implementation}

ハードウェア・スタンバイの参照コード:

```text
static long sc200ai_ioctl(struct v4l2_subdev *sd, unsigned int cmd, void *arg)
{
    ......
    switch (cmd) {
    case RKMODULE_SET_QUICK_STREAM:
            stream = *((u32 *)arg);

            if (sc200ai->standby_hw) { // hardware standby
                if (stream) {
                    if (!IS_ERR(sc200ai->pwdn_gpio))
                        gpiod_set_value_cansleep(sc200ai->pwdn_gpio, 1);
                    // Make sure __v4l2_ctrl_handler_setup can be called correctly
                    sc200ai->is_standby = false;
                    ret = sc200ai_write_reg(sc200ai->client, SC200AI_REG_MIPI_CTRL,
                        SC200AI_REG_VALUE_08BIT, SC200AI_MIPI_CTRL_ON);

                    #if IS_REACHABLE(CONFIG_VIDEO_CAM_SLEEP_WAKEUP)
                    if (__v4l2_ctrl_handler_setup(&sc200ai->ctrl_handler))
                        dev_err(&sc200ai->client->dev, "__v4l2_ctrl_handler_setup fail!");
                    if (sc200ai->cur_mode->hdr_mode != NO_HDR) {
                        if (sc200ai->cam_sw_inf) {
                            ret = sc200ai_ioctl(&sc200ai->subdev,
                                        PREISP_CMD_SET_HDRAE_EXP,
                                        &sc200ai->cam_sw_inf->hdr_ae);
                            if (ret) {
                                dev_err(&sc200ai->client->dev,
                                    "init exp fail in hdr mode\n");
                                return ret;
                            }
                        }
                    }
                    #endif

                    ret |= sc200ai_write_reg(sc200ai->client, SC200AI_REG_CTRL_MODE,
                        SC200AI_REG_VALUE_08BIT, SC200AI_MODE_STREAMING);

                    dev_info(&sc200ai->client->dev, "quickstream, streaming on: exit hw
standby mode\n");
                } else {
                    ret = sc200ai_write_reg(sc200ai->client, SC200AI_REG_CTRL_MODE,
                        SC200AI_REG_VALUE_08BIT, SC200AI_MODE_SW_STANDBY);

                    ret |= sc200ai_write_reg(sc200ai->client, SC200AI_REG_MIPI_CTRL,
                        SC200AI_REG_VALUE_08BIT, SC200AI_MIPI_CTRL_OFF);

                    if (!IS_ERR(sc200ai->pwdn_gpio))
                        gpiod_set_value_cansleep(sc200ai->pwdn_gpio, 0);

                    dev_info(&sc200ai->client->dev, "quickstream, streaming off: enter hw
standby mode\n");
                    sc200ai->is_standby = true;
                }
            }
        ......
}
```

ソフトウェア スタンバイの参照の実装:

```text
static long sc200ai_ioctl(struct v4l2_subdev *sd, unsigned int cmd, void *arg)
{
    ......
    switch (cmd) {
    case RKMODULE_SET_QUICK_STREAM:
            stream = *((u32 *)arg);
            ......
            else {  // software standby
            if (stream) {
                ret = sc200ai_write_reg(sc200ai->client, SC200AI_REG_MIPI_CTRL,
                    SC200AI_REG_VALUE_08BIT, SC200AI_MIPI_CTRL_ON);

                ret |= sc200ai_write_reg(sc200ai->client, SC200AI_REG_CTRL_MODE,
                    SC200AI_REG_VALUE_08BIT, SC200AI_MODE_STREAMING);
                dev_info(&sc200ai->client->dev, "quickstream, streaming on: exit soft
standby mode\n");
            } else {
                ret = sc200ai_write_reg(sc200ai->client, SC200AI_REG_CTRL_MODE,
                    SC200AI_REG_VALUE_08BIT, SC200AI_MODE_SW_STANDBY);

                ret |= sc200ai_write_reg(sc200ai->client, SC200AI_REG_MIPI_CTRL,
                    SC200AI_REG_VALUE_08BIT, SC200AI_MIPI_CTRL_OFF);
                dev_info(&sc200ai->client->dev, "quickstream, streaming off: enter soft
standby mode\n");
            }
        }

        break;
        ......
    }
```

#### 5.1.5 参照 {#515-references}

AOV開発では、Rockchip_Trouble_Shooting_Linux5.10_Camera_CN.pdfとRockchip_RV1106_Developer_Guide_Linux_AOV_CN.pdfが確認されています。

### 5.2 同期(マスター/スレーブ) {#52-synchronization-masterslave}

センサーは、一般的にはマスターの1つ。 同期ストリーミング/露出を必要とする2つ以上のセンサーは、制御モードの設定が必要です。通常、マスター/スレーブが適切に機能します。 以下のアプリケーションは、厳格な温度アライメントで同時暴露/出力を必要とします。

| メンバー | 説明 |
| --- | --- |
| 3D/双眼鏡/ステレオビジョン | 必須同期; それ以外の場合は、深さが不正確です。 |
| 多カメラステッチ/パノラマ | 精密な直線のためのフレームの同時性。 |
| 機械ビジョン/産業点検 | 視点を横断したシンクロ化されたサンプリング。 |
| 自動運転・ADAS | 一時的な同期は重要なことです。 |
| ビデオ会議/複数のカメラ | 厳密な同期は通常不必要なが、経験を改善します。 |

一般的な方法は、FSYNC/EFSYNC/TRIGGER/SYNC_IN信号です。 ホスト SoC は、すべてのセンサーを同時に露出/読み込み、すべての画像ストリームを時間内に揃えるようになりました。

#### 5.2.1 センサーのスレーブ モード {#521-sensor-slave-mode}

スレーブモードとは、外部MCU/SoC/DSPがセンサー通信を駆動し、クロックを通したタイミングと転送、信号を同期させ、I2C/MIPI制御を制御することを意味します。 タイミング・コミュニケーションの開始ではなく、センサーが応答します。 複数センサーシステムでは、SOC/FPGA は、FSYNC をすべてのセンサーに同時に送信し、タイムスタンプや同期コンテンツのマッチングのための露出やフレームの読み込みを開始しています。

| メンバー | 説明 |
| --- | --- |
| FSYNC (フレーム SYNC) | フレーム同期入力:外部のデジタル信号、普通GPIO/CMOSのレベル、複数のセンサーに露出/読み出しを一緒に始めることを告げます。 |
| EFSYNC(外部フレーム SYNC) | 外部フレーム同期、メーカーのネーミングは異なります。 FSYNC:ホスト送信、スレーブセンサーがすべて受信し、同期的に動作する。 |
| TRIGGER / SYNC_IN / STROBE | 外部トリガー同期入力用のセンサー名。 |

RK の多角形同期はスラブとして 1 つのマスターおよび他の人を構成します。 マスターフレームが完成したら、外部FSYNC/EFSYNCの到着は、スラベセンサーの暴露/出入口を一時位置合わせで開始します。

#### 5.2.2 ドライバーの実装 {#522-driver-implementation}

1. マスター/スレーブ登録設定をデータシートまたはメーカーのFAEから取得します。

```text
/* sync mode regs */
static __maybe_unused const struct regval sc200ai_interal_sync_master_start_regs[] = {
    {0x300a, 0x24}, //sync as output PAD
    {0x3032, 0xa0},
    {0x3222, 0x00}, //master mode
    {0x3216, 0x00},
    {0x3217, 0x04},
    {REG_NULL, 0x00},
};

static __maybe_unused const struct regval sc200ai_interal_sync_master_stop_regs[] = {
    {REG_NULL, 0x00},
};

static __maybe_unused const struct regval sc200ai_interal_sync_slaver_start_regs[] = {
    {0x3222, 0x02}, //slave mode
    {0x3230, 0x00},
    {0x3231, 0x04}, //Rows Before Read
    {0x3224, 0x82}, //fsync trigger
    {REG_NULL, 0x00},
};

static __maybe_unused const struct regval sc200ai_interal_sync_slaver_stop_regs[] = {
    {REG_NULL, 0x00},
};
```

2. 同期モード変数を追加します。

```text
struct sc200ai {
    ......
    enum rkmodule_sync_mode sync_mode;
    ......
};
```

一般的な同期モード定義:

```text
/*
 * sensor exposure sync mode
 */
enum rkmodule_sync_mode {
    NO_SYNC_MODE = 0,
    EXTERNAL_MASTER_MODE,
    INTERNAL_MASTER_MODE,
    SLAVE_MODE,
    SOFT_SYNC_MODE,
};
```

DTSセンサーノードの同期特性を解析し、アクティブモードを決定。

```text
static int sc200ai_probe(struct i2c_client *client,
             const struct i2c_device_id *id)
    ......
    ret = of_property_read_string(node, RKMODULE_CAMERA_SYNC_MODE,
                      &sync_mode_name);
    if (ret) {
        sc200ai->sync_mode = NO_SYNC_MODE;
        dev_err(dev, "could not get sync mode!\n");
    } else {
        if (strcmp(sync_mode_name, RKMODULE_EXTERNAL_MASTER_MODE) == 0) {
            sc200ai->sync_mode = EXTERNAL_MASTER_MODE;
            dev_info(dev, "sync_mode = [EXTERNAL_MASTER_MODE]\n");
        } else if (strcmp(sync_mode_name, RKMODULE_INTERNAL_MASTER_MODE) == 0) {
            sc200ai->sync_mode = INTERNAL_MASTER_MODE;
            dev_info(dev, "sync_mode = [INTERNAL_MASTER_MODE]\n");
        } else if (strcmp(sync_mode_name, RKMODULE_SLAVE_MODE) == 0) {
            sc200ai->sync_mode = SLAVE_MODE;
            dev_info(dev, "sync_mode = [SLAVE_MODE]\n");
        } else if (strcmp(sync_mode_name, RKMODULE_SOFT_SYNC_MODE) == 0) {
            sc200ai->sync_mode = SOFT_SYNC_MODE;
            dev_info(dev, "sync_mode = [SOFT_SYNC_MODE]\n");
        } else {
            dev_info(dev, "sync_mode = [NO_SYNC_MODE]\n");
        }
    }
    ......
```

関連マクロ:

```text
#define RKMODULE_CAMERA_SYNC_MODE       "rockchip,camera-module-sync-mode"
#define RKMODULE_INTERNAL_MASTER_MODE   "internal_master"
#define RKMODULE_EXTERNAL_MASTER_MODE   "external_master"
#define RKMODULE_SLAVE_MODE             "slave"
#define RKMODULE_SOFT_SYNC_MODE         "soft_sync"
```

3. ストリームスタートでは、センサー同期モードに応じてプログラムの異なるレジスタをプログラムします。

```text
static int __sc200ai_start_stream(struct sc200ai *sc200ai)
{
    int ret = 0;
    ......
    if (!sc200ai->is_thunderboot) {
        ret = sc200ai_write_array(sc200ai->client, sc200ai->cur_mode->reg_list);
        if (ret)
            return ret;

        ......

        if (sc200ai->sync_mode == INTERNAL_MASTER_MODE ||
            sc200ai->sync_mode == SOFT_SYNC_MODE) {
            ret |= sc200ai_write_array(sc200ai->client,
                           sc200ai_interal_sync_master_start_regs);
        } else if (sc200ai->sync_mode == EXTERNAL_MASTER_MODE) {
            ret |= sc200ai_write_array(sc200ai->client,
                           sc200ai_interal_sync_slaver_start_regs);
        } else if (sc200ai->sync_mode == SLAVE_MODE) {
            ret |= sc200ai_write_array(sc200ai->client,
                           sc200ai_interal_sync_slaver_start_regs);
        }
        if (ret) {
            dev_err(&sc200ai->client->dev,
                "write sync regs failed\n");
            return ret;
        }
    }

    if (sc200ai->sync_mode == NO_SYNC_MODE)
        ret |= sc200ai_write_reg(sc200ai->client, SC200AI_REG_CTRL_MODE,
                     SC200AI_REG_VALUE_08BIT, SC200AI_MODE_STREAMING);
    return ret;
}
```

4. RKAIQの同期モードを設定/get。 DTS がセンサーの同期を構成しない場合、RKAIQ インターフェイスは ioctl による多角形の同期を設定できます。

```text
static long sc200ai_ioctl(struct v4l2_subdev *sd, unsigned int cmd, void *arg)
{
    ......
    case RKMODULE_GET_SYNC_MODE:
        sync_mode = (u32 *)arg;
        *sync_mode = sc200ai->sync_mode;
        break;
    case RKMODULE_SET_SYNC_MODE:
        sync_mode = (u32 *)arg;
        if (sync_mode) {
            sc200ai->sync_mode = *sync_mode;
            dev_info(&sc200ai->client->dev, "set sync mode is: %s\n",
                 ((*sync_mode == EXTERNAL_MASTER_MODE) ||
                  (*sync_mode == SLAVE_MODE)) ? "secondary" : "primary");
        } else {
            dev_info(&sc200ai->client->dev, "set sync mode is: NO_SYNC_MODE\n");
        }
        break;
    ......
}
```

### 5.3 フラッシュ制御 {#53-flash-control}

センサーのドライバーはPWMかGPIOのフラッシュ単位を制御できます。 アプリケーションレイヤーフラッシュオン/オフ制御のために、関連するパラメータを正しく設定します。

#### 5.3.1 ドライバーの実装 {#531-driver-implementation}

1. ヘッダー

```text
#include "light_ctl.h"
```

2. 制御変数の追加

```text
struct xxxx {
    ......
    bool                    enable_light_ctl;
    struct rk_light_param   light_param;
    ......
}；
```

3. ハンドル ioctl RKCIS_CMD_FLASH_LIGHT_CTRL

```text
static long xxxx_ioctl(struct v4l2_subdev *sd, unsigned int cmd, void *arg)
    ......
    struct rk_light_param *light_param;
    ......
    case RKCIS_CMD_FLASH_LIGHT_CTRL:
        dev_info(&mis5001->client->dev, "set flash light param\n");
        light_param = (struct rk_light_param *)arg;
        if (light_param->light_enable) {
            memcpy(&mis5001->light_param, light_param, sizeof(struct rk_light_param));
            mis5001->enable_light_ctl = true;
        } else {
            mis5001->enable_light_ctl = false;
        }
        ret = light_ctl_write(mis5001->module_index, light_param);
        break;

    ......
};

static long xxxx_compat_ioctl32(struct v4l2_subdev *sd,
                   unsigned int cmd, unsigned long arg)
{
        ......
        struct rk_light_param *light_param;
        ......
        switch (cmd) {
        ......
        case RKCIS_CMD_FLASH_LIGHT_CTRL:
            light_param = kzalloc(sizeof(*light_param), GFP_KERNEL);
            if (!light_param) {
                ret = -ENOMEM;
                return ret;
            }

            ret = copy_from_user(light_param, up, sizeof(*light_param));
            if (!ret)
                ret = mis5001_ioctl(sd, cmd, light_param);
            else
                ret = -EFAULT;
            kfree(light_param);
            break;
        }
        .....
}
```

#### 5.3.2 参照 {#532-references}

7.2 セクション、実装の詳細については、Rockchip_Trouble_Shooting_Linux5.10_Camera_CN.pdf でイルミネーションライト制御を参照してください。

### 5.4決断の切換え {#54-resolution-switching}

異なるシナリオで異なるセンサー解像度を使用する場合があります。 ドライバーは、上層のコマンドに応答して、解像度を切り替えます。

#### 5.4.1 ドライバーの実装 {#541-driver-implementation}

参照コード:

```text
static int sc200ai_set_setting(struct sc200ai *sc200ai, struct rk_sensor_setting *setting)
{
    int i = 0;
    int cur_fps = 0;
    s64 h_blank, vblank_def;
    u64 pixel_rate = 0;
    const struct sc200ai_mode *mode = NULL;
    const struct sc200ai_mode *match = NULL;

    dev_info(&sc200ai->client->dev,
        "sensor setting: %d x %d, fps:%d fmt:%d, mode:%d\n",
        setting->width, setting->height,
        setting->fps, setting->fmt, setting->mode);

    for (i = 0; i < ARRAY_SIZE(supported_modes); i++) {
        mode = &supported_modes[i];
        if (mode->width == setting->width &&
            mode->height == setting->height &&
            mode->hdr_mode == setting->mode &&
            mode->bus_fmt == setting->fmt) {
            cur_fps = DIV_ROUND_CLOSEST(mode->max_fps.denominator, mode->max_fps.numerator);
            if (cur_fps == setting->fps) {
                match = mode;
                break;
            }
        }
    }

    if (match) {
        dev_info(&sc200ai->client->dev, "-----%s: match the support mode, mode idx:%d-----
\n",
            __func__, i);
        sc200ai->cur_mode = mode;

        h_blank = mode->hts_def - mode->width;
        __v4l2_ctrl_modify_range(sc200ai->hblank, h_blank,
                     h_blank, 1, h_blank);
        vblank_def = mode->vts_def - mode->height;
        __v4l2_ctrl_modify_range(sc200ai->vblank, vblank_def,
                     SC200AI_VTS_MAX - mode->height,
                     1, vblank_def);
        __v4l2_ctrl_s_ctrl(sc200ai->link_freq, mode->mipi_freq_idx);
        pixel_rate = (u32)link_freq_menu_items[mode->mipi_freq_idx] /
                 mode->bpp * 2 * SC200AI_LANES;
        __v4l2_ctrl_s_ctrl_int64(sc200ai->pixel_rate, pixel_rate);
        dev_info(&sc200ai->client->dev, "freq_idx:%d pixel_rate:%lld\n",
            mode->mipi_freq_idx, pixel_rate);
        sc200ai->cur_vts = mode->vts_def;
        sc200ai->cur_fps = mode->max_fps;

        dev_info(&sc200ai->client->dev, "hts_def:%d cur_vts:%d cur_fps:%d\n",
            mode->hts_def, mode->vts_def,
            sc200ai->cur_fps.denominator / sc200ai->cur_fps.numerator);
    } else {
        dev_err(&sc200ai->client->dev, "couldn't match the support modes\n");
        return -EINVAL;
    }

    return 0;
}

static long sc200ai_ioctl(struct v4l2_subdev *sd, unsigned int cmd, void *arg)
    ......
    struct rk_sensor_setting *setting;
    ......

    switch (cmd) {
    ......
    case RKCIS_CMD_SELECT_SETTING:
        setting = (struct rk_sensor_setting *)arg;
        ret = sc200ai_set_setting(sc200ai, setting);
        break;

    ......
    }
}
```

### 5.5 複数のレーン構成をサポート {#55-supporting-multiple-lane-configurations}

ホストプラットフォーム、センサーカウント、パフォーマンス、配線は、異なるレーンのカウントのためのレジスタシーケンスを必要とする場合があります。 ドライバーは、この互換性をサポートしています。

#### 5.5.1 ドライバーの実装 {#551-driver-implementation}

参照コード:

```text
// 4 Lane 寄存器配置⽀持列表
static const struct sc450ai_mode supported_modes_4lane[] = {
    {
        ...
    },
    {
        ...
    },
};
// 2 Lane 寄存器配置⽀持列表
static const struct sc450ai_mode supported_modes_2lane[] = {
    {
        ...
    },
    {
        ...
    },
}
static int sc450ai_probe(struct i2c_client *client,
             const struct i2c_device_id *id)
{
    struct device_node *node = dev->of_node;
    struct device_node *endpoint;
    ......
    endpoint = of_graph_get_next_endpoint(dev->of_node, NULL);
    if (!endpoint) {
        dev_err(dev, "Failed to get endpoint\n");
        return -EINVAL;
    }
    ret = v4l2_fwnode_endpoint_parse(of_fwnode_handle(endpoint),
        &sc450ai->bus_cfg);
    of_node_put(endpoint);
    if (ret) {
        dev_err(dev, "Failed to get bus config\n");
        return -EINVAL;
    }

    // 根据dts配置的lane数选择不同的寄存器⽀持列表数组
    if (sc450ai->bus_cfg.bus.mipi_csi2.num_data_lanes == 4) {
        sc450ai->supported_modes = supported_modes_4lane;
        sc450ai->cfg_num = ARRAY_SIZE(supported_modes_4lane);
        dev_info(dev, "detect sc450ai lane: %d\n",
             sc450ai->bus_cfg.bus.mipi_csi2.num_data_lanes);
    } else {
        sc450ai->supported_modes = supported_modes_2lane;
        sc450ai->cfg_num = ARRAY_SIZE(supported_modes_2lane);
        dev_info(dev, "detect sc450ai lane: %d\n",
             sc450ai->bus_cfg.bus.mipi_csi2.num_data_lanes);
    }
    ......
}
```

2Lane/4Lane supported_modes では、プローブは DTS レーンのカウントを bus_cfg.bus.mipi_csi2.num_data_lanes に解析し、対応するモードリストと cfg_num カウントを初期化します。

### 5.6 その他 {#56-other}

## 6. .. トラブルシューティング {#6-troubleshooting}

### 6.1センサーは、認識されない、調査かI2Cの失敗をします {#61-sensor-unrecognized-probe-or-i2c-failure}

ソースは、RKISP/RKCIFではなく、電力供給要件に認識されていないセンサーIDを属性します。 注文確認:

1. 修正7ビットI2CスレーブID、8ビット値ではありません。

2. MCLK 出力と正しい広さ; 通常 24Mhz, 時々 27Mhz.

3. 必要な電源入力シーケンス:データシート仕様のavdd、dvdd、正しいPWDN/RESET GPIO構成。

#### 6.1.1 MCLK/VDDは測定できません {#611-mclkvdd-cannot-be-measured}

ドライバーは、必要に応じてMCLK/電源のみを有効にします。 デバッグのために、ソースは一時的にpower_off()をコメントすることを示唆しているので、測定のために残っている電力。 帯電防止帯域幅をチェックしてください。少なくとも48Mをお勧めします。

1. MCLK が正しくない: drivers/media/i2c/ov5695.c を参照して下さい。

2. GPIOは別のモジュールで占有:カーネルログは、通常これを報告します。 io コマンドは、ピン ctrl レジスタの設定を調べることができます。

#### 6.1.2 センサーの電源シーケンシングを確認します {#612-verify-sensor-power-up-sequencing}

oscilloscope を使用して、各供給のシーケンスを確認し、データシートに対する遅延を行います。 一部のセンサー、例えば、ov5695は、VDDの注文を必要としず、regulator_bulkを使用していません。 その他、例 ov2685.cは、avdd_regulatorおよびdovdd_regulatorのような個々の調整装置を発注する必要性を発注しました。 実際の要件に応じて選択してください。

### 6.2 デフォルト exp_def、hts_def および vts_def 値 {#62-default-exp_def-hts_def-and-vts_def-values}

センサーメーカーにご相談ください。 それ以外の場合は、データシートにレジスタを見つけ、レジスタリストから初期化値を読みます。 SC200AIの例:

```text
#define SC200AI_REG_VTS_H       0x320e
#define SC200AI_REG_VTS_L       0x320f
...
static const struct regval sc200ai_linear_10_1920x1080_30fps_regs[] = {
    ...
    //HTS=1100*2=2200
    {0x320c, 0x04},
    {0x320d, 0x4c},
    //VTS=1125
    {0x320e, 0x04},
    {0x320f, 0x65},
    ...
};

static const struct sc200ai_mode supported_modes[] = {
    {
        .width = 1920,
        .height = 1080,
        .max_fps = {
            .numerator = 10000,
            .denominator = 300000,
        },
        .exp_def = 0x0080,  // exp曝光默认值，⼀般应⼩于vts默认值，最⼤vts_def - 8 (曝光⾏，具体减去
多少，参考 Sensor ⼿册，可能4/8/10)
        .hts_def = 0x44C * 2,// hts默认值填写对应寄存器列表中给出的默认值(可乘倍数)
        .vts_def = 0x0465,  // vts默认值填对应寄存器列表中给出的默认值
        ...
    },
    ...
};
```

### 6.3 link_freqおよびpixel_rateの価値 {#63-link_freq-and-pixel_rate-values}

link_freqは、実際のMIPIクロック周波数です, ない 24M MCLK しかし MIPI dn/dpのclk. メーカー情報やデータシートのパラメーターを優先します。 一般的に、実際の値はHzの次の結果よりも下がりません。

```text
link_freq = width * height * fps * bits_per_pixel / lanes / 2
```

link_freqが不明な場合は、オシロスコープで測定します。 pixel_rateは1秒あたりのピクセル転送です。link_freqの決定後、次のように計算します。

```text
pclk = link_freq * 2 * lanes / bits_per_pixel
```

### 6.4 センサーの運用はいつですか? {#64-when-is-a-sensor-operational}

センサーIDとI2Cの読み取り/書き込み操作を最初に検証します。メディアctl -p -d /dev/media0は、名前、解像度、その他のセンサー情報を表示するべきです。

```text
# media-ctl -p -d /dev/media0 | tail -n 30
                -> "rkcif_tools_id2":0 []
        pad11: Source
                -> "stream_cif_mipi_id0":0 []
                -> "stream_cif_mipi_id1":0 []
                -> "stream_cif_mipi_id2":0 []
                -> "stream_cif_mipi_id3":0 []
                -> "rkcif_scale_ch0":0 []
                -> "rkcif_scale_ch1":0 []
                -> "rkcif_scale_ch2":0 []
                -> "rkcif_scale_ch3":0 []
                -> "rkcif_tools_id0":0 []
                -> "rkcif_tools_id1":0 []
                -> "rkcif_tools_id2":0 [ENABLED]

- entity 58: rockchip-csi2-dphy0 (2 pads, 2 links)
             type V4L2 subdev subtype Unknown flags 0
             device node name /dev/v4l-subdev1
        pad0: Sink
                [fmt:SBGGR10_1X10/1920x1080@10000/300000 field:none]
                <- "m00_b_sc200ai 4-0030":0 [ENABLED]
        pad1: Source
                -> "rockchip-mipi-csi2":0 [ENABLED]

- entity 63: m00_b_sc200ai 4-0030 (1 pad, 1 link)
             type V4L2 subdev subtype Sensor flags 0
             device node name /dev/v4l-subdev2
        pad0: Source
                [fmt:SBGGR10_1X10/1920x1080@10000/300000 field:none]
                -> "rockchip-csi2-dphy0":0 [ENABLED]
```

メディアctl/v4l2-ctl がパッケージされていない場合は、dmesg を使用してカーネルログのセンサーの検出を成功に検査します。 キャプチャ時に、MIPI/ISPエラーなしでデータを出力し、アプリケーションはフレームを受け取る必要があります。

### 6.5 CRC/ECC エラーでストリーミング {#65-streaming-with-crcecc-errors}

#### 6.5.1 エラーソースとログの詳細を特定する {#651-identify-error-source-and-log-details}

ERR1、ERR2、CRC、ECC、マイピ、csi2、およびphyのdmesg/kernelのログを正確に検索します。 Rockchip CSI/PHY ドライバーは、通常、エラー時に詳細なレジスタの状態を印刷します。 ERR1/ERR2のエラーコードとVC(仮想チャネル)番号を記録します。 典型的なログ:

```text
[  126.741234] rockchip-mipi-csi2 feaa0000.csi2-dphy: ERR1: 0x00000040 (ECC Error,
VC1), FIFO overflow? Check timings!
[  126.741259] rockchip-mipi-csi2 feaa0000.csi2-dphy: ERR2: 0x00000010 (CRC Error,
VC0)
```

エラータイプ: ERR1 (CSIS_ERR1) は、ECC、フレーム形式、パケットヘッダーチェックなどのプロトコルエラーがよく示します。 ERR2 (CSIS_ERR2) は、多くの場合、輸送エラーを示します。受信機 FIFO オーバーフロー、タイムアウト、またはコードエラーを同期します。 CRC Error は、パケットチェックサムの不一致/ビットのフリップを意味します。 ECC エラーは、ヘッダーのエラー検出/補正が失敗することを意味します。通常、より深刻で物理的なレイヤーにポインティングします。 オーバーフローは、受信機FIFOのオーバーフロー、通常はタイミングのミスマッチです。

#### 6.5.2 ソフトウェア構成(ドライバ/DTS) {#652-software-configuration-driverdts}

マッチセンサーのタイミング:ドライバーHTS (総幅)およびVTS (合計の高さ)はSoC CSI2-DPHYの受信機構成に一致しなければなりません。 ミスマッチは、FIFO オーバーフロー(ERR2 オーバーフロー)を引き起こす可能性があります。 確認:

```text
media-ctl -p -d /dev/mediaX  # 查看 Entity 之间的链路和当前格式
v4l2-ctl -d /dev/v4l-subdevY --get-fmt-video # 查看 Sensor 输出格式
v4l2-ctl -d /dev/v4l-subdevZ --get-fmt-video # 查看 CSI-DPHY 输⼊格式
```

センサのMIPI出力速度をSOC CSI-DPHY最大で保持します。 ソースリストはRK3566およびRK3588の2.5Gbps /レーンです。 センサ MIPI VC番号(例:MiPI VC) 0/1)は、DTSでcsi2_dphyまたはrkcif_mipi_lvdsにマッチしなければなりません。 ソースはCRCエラーと誤って一致します。 csi2_dphy ノードを確認します。

```text
csi2_dphy_hw: csi2-dphy@fedc0000 {
    compatible = "rockchip,rk3588-csi2-dphy-hw";
    clocks = ...; // 时钟配置必须正确
    resets = ...;
    rockchip,hw = <&csi2_dphy0>; // 硬件版本
};
csi2_dphy0: csi2-dphy0 {
    compatible = "rockchip,rk3568-csi2-dphy";
    phys = <&mipi_dphy0>; // 指向正确的PHY
    phy-names = "dphy";
    ports {
        port@0 {
            reg = <0>;
            #address-cells = <1>;
            #size-cells = <0>;
            // 关键点: CSI 接收 VC 设置
            endpoint {
                remote-endpoint = <&sensor_out>;
                data-lanes = <1 2 3 4>; // Lane数量必须匹配Sensor
                virtual-channel-index = <0>; // 必须等于Sensor输出VC
            };
        };
    };
};
```

クロック/パワー:正しい、対立センサー、MIPI DPHYおよびCSI2ホストコントローラ周波数をチェックします。 DOVDD/AVDD/DVDD は仕様内に残さなければなりません; 測定のさざ波 &lt;50mV 振動計と。

#### 6.5.3 ハードウェアリンク(90%以上の物理層の問題の要求をソース) {#653-hardware-link-source-claims-over-90-physical-layer-problems}

物理的な関係:FPCをreseatし、締めて下さい、そして既知のよい取り替えをテストして下さい。 酸化・汚染の接触を点検し、精密電子洗剤ときれいにして下さい。 ソースは、差動インピーダンス100Ω±10%を指しています。ケーブルが悪いと、一般的な原因となります。

信号の完全性はoscilloscope/protocolの検光子を要求します。 騒音 &lt;50mV pk-pk のためのあらゆるセンサーの供給、特に 1.2V/1.8V DVDD を測定して下さい。 センサーCLK+/CLK-およびDATA-テストポイントでは、ソースは:目の高さ≥100mVの目の幅≥0.4 UIおよび単調の明確な端(閉鎖された/ぼろの目は重要です);足の率1.5–4V/nsはD-PHY版によって;オーバーシュート/リング&lt;20% Vdiff PP; 一般的なモードノイズ &lt;100mV; データ・ツー・クロック スキュー &lt;0.3 UI. 500Mbpsなどの低MIPIレートを試して、エラーが消えているかどうかを確認します。

MCLK を、通常 24MHz/27MHz 点検して下さい: 頻度安定性 ±50ppm の段階のジッタ &lt;50ps RMS。 シールドケーブルを使用し、プローブグラウンドループを最小限に抑えます。 ソースは、SOCボード地上インピーダンス&lt;1Ωにセンサーボードを与えます。 無線LAN/DC-DC高周波回路、モーターおよび強い磁場から離れた保って下さい。

#### 6.5.4 システム検証/デバッグ {#654-system-validationdebugging}

物理的な配線、特に車線の極性反転および車線の偏光設定に対してDTSでデータ車線の注文/countを確認してください。 出力をe.gに削減して下さい。 320x240 @10fps; エラーを消失すると、帯域幅/信号品質制限が示唆されます。 内部カラーバー/チェックボードを有効にして、アナログキャプチャをバイパスし、MIPIを直接テストします。 /etc/init.d/ で rkisp_3A_server を有効にして、RK ISP の詳細なログを使用できます。 v4l2-ctl で監視:

```text
v4l2-ctl -d /dev/video0 --stream-mmap --stream-count=100 --stream-skip=100
```

温度:高温は信号の質を劣化させます。 誤差率が温度で上昇するかどうか観察(ソース例:周囲の&gt;85°C)。

#### 6.5.5 緊急トラブルシューティング戦略 {#655-emergency-troubleshooting-strategies}

1. 最初に MIPI 率を、テストのための &lt;1.5Gbps/lane に減らして下さい。

2. 1レーンのみ試してみてください。

3. 関係のない周辺機器を取り外し、CPU/GPUクロックを削減して干渉を分離します。

4. 特にPCBインピーダンスが疑われる場合センサー モジュール、中心板またはマザーボードを取り替えて下さい。

#### 6.5.6 典型的な是正措置 {#656-typical-corrective-measures}

物理層の問題(ソース:90%):高品質の100Ω±5% MIPIケーブルで置き換えます。 PCBの差分痕を短くし、スタブで削除し、ペア間隔を増加させます。 ソースは、50Ωの終了を地面に提案します。 ソフトウェアの問題(ソース:9%):VTS、HTS、ピクセルクロックを正確に一致させます。 VCインデックス/レーンマッピングを修正します。 ドライバ/ファームウェア、特にMIPI PHYファームウェアを更新します。

ハードウェア設計の欠陥(ソース: 1%):電力分布を再設計し、LDOフィルタリングを追加します。高精度の結晶/クロックバッファを使用して、ESD保護/TVS選択を改善します。

#### 6.5.7 センサーインデックス {#657-sensor-index}

デバイスインデックスとして、ロックチップ、カメラモジュールインデックスをDTSに設定します。 libkaiqとrockitはセンサーインデックスを好む。 tool_serverを調整するだけでなく、この方法のデバイスを見つける。 明示的な -d を使用せずにツール 0. 推奨指標:単体カメラ 0 / 2カメラ 0 / 1 / 2/3 ...

## 7. . 参照文書 {#7-reference-documents}

センサードライバーを書くのは1ステップだけ。 プラットフォームDTSの設定、高速ブート/AOV製品や画像出力の問題については、以下を参照してください。

1. Rockchip_Driver_Guide_VI_CN.pdf、最後のバージョン:v1.2.0

2. Rockchipは、Camera.pdf、最後のバージョンのためにクイックスタート:v1.0.0

3. Rockchip_Trouble_Shooting_Linux5.10_Camera_CN.pdf

4. Rockchip_Developer_Guide_Linux_AOV_CN.pdf

## 8. . おすすめ商品 {#8-appendices}

### 8.1 CIS V4L2制御 {#81-cis-v4l2-controls}

| メンバー | 説明 |
| --- | --- |
| V4L2_CID_VBLANK | 縦型ブランキング:イメージデータなしで各フレームの後にアイドル期間。 単位:ライン。 各線は同じサブデバイスでV4L2_CID_PIXEL_RATEで横のブランクとイメージ幅です。 |

| メンバー | 説明 |
| --- | --- |
| V4L2_CID_HBLANK | 横の空白:出力なしであらゆるイメージ データ ラインの後のアイドル期間。 単位:ピクセル。 |
| V4L2_CID_EXPOSURE | フレーム間隔によって限られるセンサーの露出の時間。 |
| V4L2_CID_ANALOGUE_GAIN | A/D変換前のアナログドメインで適用されたピクセル行列のすべての色コンポーネントに影響を与える利益。 |
| V4L2_CID_PIXEL_RATE | サブdev ソース パッド、ピクセル/秒でのみピクセル レートを読み込みます。 MIPI の例: pixel_rate = link_freq * 2 * nr_of_lanes/bits_per_sample |
| V4L2_CID_LINK_FREQ | Hz のデータバス周波数。 メディアバスピクセルコードとバスタイプ(クロック/サンプル)を組み合わせて、ピクセル配列でV4L2_CID_PIXEL_RATEを定義するか、または非センサーの場合は他の場所で定義します。 フレームレートはピクセルクロック、画像幅/高さおよび横/垂直ブランキングに従います。 ピクセルアレイサブデベロッス外でピクセルレート制御はフレームレートを計算するのに不十分です。配列では、他の空白が許可されていないため、値が正確に空白になります。 目的の水平/縦のブランクによってフレーム率を選んで下さい。 |

### 8.2 MEDIA_BUS_FMTリスト {#82-media_bus_fmt-list}

| CISセンサータイプ | センサー出力フォーマット |
| --- | --- |
| バイエル RAW | MEDIA_BUS_FMT_SBGGR10_1X10 MEDIA_BUS_FMT_SRGGB10_1X10 MEDIA_BUS_FMT_SGBRG10_1X10 MEDIA_BUS_FMT_SGRBG10_1X10 MEDIA_BUS_FMT_SRGGB12_1X12 MEDIA_BUS_FMT_SBGGR12_1X12 MEDIA_BUS_FMT_SGBRG12_1X12 MEDIA_BUS_FMT_SGRBG12_1X12 MEDIA_BUS_FMT_SRGGB8_1X8 MEDIA_BUS_FMT_SBGGR8_1X8 MEDIA_BUS_FMT_SGBRG8_1X8 MEDIA_BUS_FMT_SGRBG8_1X8 |
| YUV | MEDIA_BUS_FMT_YUYV8_2X8 MEDIA_BUS_FMT_YVYU8_2X8 MEDIA_BUS_FMT_UYVY8_2X8 MEDIA_BUS_FMT_VYUY8_2X8 MEDIA_BUS_FMT_YUYV10_2X10 MEDIA_BUS_FMT_YVYU10_2X10 MEDIA_BUS_FMT_UYVY10_2X10 MEDIA_BUS_FMT_VYUY10_2X10 MEDIA_BUS_FMT_YUYV12_2X12 MEDIA_BUS_FMT_YVYU12_2X12 MEDIA_BUS_FMT_UYVY12_2X12 MEDIA_BUS_FMT_VYUY12_2X12 |
| Y(モノクロ)、生BWセンサーのみ | MEDIA_BUS_FMT_Y8_1X8 MEDIA_BUS_FMT_Y10_1X10 MEDIA_BUS_FMT_Y12_1X12 |

### 8.3 カメラの参照のドライバー {#83-camera-reference-drivers}

| CISデータインターフェイス | CIS出力データ型 | フレーム/フィールド | リファレンスドライバ |
| --- | --- | --- | --- |
| MIPI | バイエル RAW | フレーム | 0.3M ov7750.c gc0403.c 0.9M jx_h62.c jx_h63p 1.2M ov9750.c jx-h65.c mia1321.c 2M jx_f37.c mis20s1.c mis2031.c ov2685.c ov2680.c ov2735.c ov02g10.c ov02b10.c gc2385.c gc2355.c gc2053.c gc2093.c sc2232.c sc2239.c sc223a.c sc2310.c sc2336.c sc2336p.c sc230ai.c sc231hai.c sc235hai.c sc210iot.c sp250a.c 4M gc4c33.c jx_k04.c jx_k17.c mis4001.c mis40c1.c mis40h1.c ov4686.c ov4688.c ov4689.c os04c10.c os04a10.c sc401ai.c sc4236.c sc450ai.c sc485sl.c imx347.c 5M mis5001.c os05a20.c ov5695.c ov5648.c ov5670.c gc5024.c gc5025.c gc5035.c hm5040.c sc5239.c hynix_hi556.c 8M ar0822.c gc8613.c mis8001.c ov8858.c os08a10.c os08a20.c sc8220.c sc830ai.c sc835hai.c sc850sl.c imx378.c imx317.c imx219.c gc8034.c hynix_hi846.c s5kgm1sp.c s5k4h7yx.c 13M ov13850.c ov13b10.c imx258.c ov12d2q.c |
| MIPI | ベイヤー生HDR | フレーム | 2M imx307.c imx327.c imx462.c gc2093.c ov02k10.c ov2718.c sc200ai.c sc2310.c jx-f37.c 4M ov4689.c os04a10.c imx347.c imx464.c sc4238.c 5M imx335.c os05a20.c sc500ai.c 8M imx334.c imx415.c |
| MIPI | YUV | フレーム | 2M gc2145.c |
| MIPI | RAW帯域幅 | フレーム | 0.3M ov7251.c 1M ov9281.c 1.3M sc132gs.c |
| MIPI | YUV | フィールド | tc35874x.c |
| ITU.BT60 | バイエル RAW |  | 2M imx323.c ar0230.c |
| ITU.BT601 | YUV |  | 0.3M gc0329.c gc0312.c gc032a.c 2M gc2145.c gc2155.c gc2035.c bf3925.c |
| ITU.BT601 | RAW帯域幅 |  | 0.3M sc031gs.c 1.3M sc032gs.c |
| ITU.BT656 | バイエル RAW |  | 2M imx323.c (支えられる場合もあります) |

{% endraw %}
