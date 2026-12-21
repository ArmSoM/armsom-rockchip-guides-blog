---
title: 'Rockchip Dr.G: 診断、周波数、RGA/GPU/VOPテストの表示'
description: 'Rockchip Dr.G: 診断、周波数、RGA/GPU/VOPテストの表示'
excerpt: 'Rockchip Dr.G: 診断、周波数、RGA/GPU/VOPテストの表示'
translation_key: 267-rockchip-dr-g
slug: 267-rockchip-dr-g
lang: ja
date: '2026-10-30'
author: ArmSoM 編集部 · Rockchip 資料に基づく
category: android
products: []
tags:
- ArmSoM
- Rockchip
- アンドロイド
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

このガイドは、カーネル4.4でリストされているRockchipAndroid 7.1/8.1/9.0プラットフォーム用のバイリンガルDr.G V1.5ソースに従います。 ArmSoM ボードと新しい BSP がテストされていない: SoC、カーネル、32 ビット ランタイム ライブラリ、ツール、ドライバの検証 キャプチャした結果はメーカーの一例で、ArmSoM測定ではありません。 バイナリPDFは、すべての4言語で保持されている端末画像の1セットを共有します。別々の英語セットは提供されていません。 コマンドと説明のコンフリクトは、サイレントが修正されたのではなく、どこで起こるかを識別されます。 [ArmSoM のドキュメント](https://docs.armsom.org/)を参照してください。

## 1 主な機能 {#1-main-functions}

Dr.G は、ルーチン表示のデバッグから自動診断ツールにスクリプトとアプリケーションを組み合わせます。システム情報/ログ収集、周波数クエリ/設定、バス優先クエリ/設定、RGA/GPU/VOP 自動テストおよび自動ログ解析。 リーダーは、問題そのものを調べることができます。 ログとシステムの状態を収集することで、顧客と開発者間の事前のやり取りとコードの同期が削減されます。

## 2 プラットフォーム依存関係 {#2-platform-dependencies}

### 2.1 サポートされているプラットフォーム {#21-supported-platforms}

ソースターゲットカーネル4.4. リストされたプラットフォームとAndroidバージョンが続きます。ヘルプコマンドは次のようになります。

| SoC | アンドロイド |
|---|---|
| RK3368 | 7.1, 8.1, 9.0 |
| RK3288 | 7.1, 8.1, 9.0 |
| RK3399 | 7.1, 8.1, 9.0 |
| RK3328 | 8.1, 9.0 |
| RK3126C | 8.1, 9.0 |
| RK3326 | 8.1, 9.0 |

```sh
dr-g -h
```

![ヘルプコマンド(PDF6)](/docs/rockchip-dr-g/images/bilingual-p006-1.webp)

ヘルプコマンド(PDF6)

### 2.2 Androidの依存関係 {#22-android-dependencies}

プラットフォーム全体での互換性のために、Dr.Gは32ビットのバイナリで、`/system/bin`で推奨されています。 `librga.so not found` などのライブラリが欠落している場合、対応する `.so` を `/vendor/lib/` から `/system/lib/` にコピーします。 ソースのプッシュスクリプトはこれを自動的に実行します。

![空白の依存エラー(PDF6)](/docs/rockchip-dr-g/images/bilingual-p006-2.webp)

空白の依存エラー(PDF6)

### 2.3 実行可能アーカイブ {#23-executable-archives}

| 投稿ナビゲーション | アンドロイド |
|---|---|
| `dr-g-release_for_Android_7.1_v1.5.tar.gz` | 7.1 |
| `dr-g-release_for_Android_8.1_v1.5.tar.gz` | 8.1 |
| `dr-g-release_for_Android_9.0_v1.5.tar.gz` | 9.0 |

マッチングアーカイブを抽出し、ADB接続と作業の`adb root`、`adb remount`、`adb shell`を確保し、`only_push_dr-g.bat`を実行して、ターゲットボードにインストールし、そこで診断します。

![インストールスクリプト(PDF 7)](/assets/localized/figures/en/f9759d69d8ccfcf9caf2.webp)

インストールスクリプト(PDF 7)

## 3 使用法 {#3-usage}

### 3.1 システム情報とログキャプチャ {#31-system-information-and-log-capture}

#### 3.1.1 コマンド {#311-command}

```sh
dr-g -dump-info
```

`manifest.xml`、`commit_id.xml`、`build.prop`、`anr_trace`、`logcat`、`dmesg`、I/Oの優先順位、CPU/GPU/DDR現在の周波数/電圧および最高の周波数、`vop_clk_summary`、現在の塀の状態、`dumpsys SurfaceFlinger`、 `ps`の現在のプロセス。 `/data/dr-g-file/dumpInfo.tar`を生成します。

![システム情報例(PDF 8)](/docs/rockchip-dr-g/images/bilingual-p008-1.webp)

システム情報例(PDF 8)

#### 3.1.2 スクリプト {#312-scripts}

`push_and_pull_dr-g.bat`をダブルクリックして、情報を収集し、現在のパスのタイムネームディレクトリに`dumpInfo.tar`を保存します。 `only_push_dr-g.bat` は、他の関数のツールをインストールするだけ、または `only_pull_dr-g.bat` はアーカイブのみを取得できます。

![ワンステップキャプチャ(PDF 9)](/assets/localized/figures/en/478c44fe50a929e49a95.webp)

ワンステップキャプチャ(PDF 9)

### 3.2 頻度照会と設定 {#32-frequency-queries-and-settings}

#### 3.2.1 最高の性能モード {#321-maximum-performance-mode}

```sh
dr-g -sys-set perf
```

CPU、GPU、DDRを最高周波数に設定し、熱制御を無効にし、アプリケーションパフォーマンスデバッグ用の新しい周波数を印刷します。 ソースは、熱制御を明示的に無効にします。 制御されたデバッグ環境で冷却を確認してください。

![頻度の上限(PDF 9)](/docs/rockchip-dr-g/images/bilingual-p009-2.webp)

頻度の上限(PDF 9)

#### 3.2.2 現在の周波数 {#322-current-frequencies}

```sh
dr-g -sys-set info
```

アプリケーションのデバッグのために現在のCPU/GPU/DDRの周波数および熱制御の状態を印刷して下さい。

![頻度照会(PDF 10)](/docs/rockchip-dr-g/images/bilingual-p010-1.webp)

頻度照会(PDF 10)

#### 3.2.3 GPU レベルを設定する {#323-set-gpu-levels}

```sh
dr-g -sys-set gpu low
dr-g -sys-set gpu mid
dr-g -sys-set gpu high
```

GPUネック診断では、CPUとDDRを最大周波数に設定し、アプリケーション動作を比較するために、周波数テーブルの低域、中または高GPUエントリを選択します。

![GPU の低(PDF 11)](/docs/rockchip-dr-g/images/bilingual-p011-1.webp)

GPU の低(PDF 11)

![GPUミドル(PDF 11)](/docs/rockchip-dr-g/images/bilingual-p011-2.webp)

GPUミドル(PDF 11)

![GPU ハイ(PDF 11)](/docs/rockchip-dr-g/images/bilingual-p011-3.webp)

GPU ハイ(PDF 11)

#### 3.2.4 CPU レベルを設定 {#324-set-cpu-levels}

```sh
dr-g -sys-set cpu low
dr-g -sys-set cpu mid
dr-g -sys-set cpu high
```

CPUボトルネック診断では、これらのコマンドはGPUとDDRを最大周波数に設定し、アプリケーション動作を比較するために、周波数テーブルの低、中または高CPUエントリを選択します。

![CPU の低い(PDF 12)](/docs/rockchip-dr-g/images/bilingual-p012-1.webp)

CPU の低い(PDF 12)

![CPUミドル(PDF 12)](/docs/rockchip-dr-g/images/bilingual-p012-2.webp)

CPUミドル(PDF 12)

![CPU 高(PDF 12)](/docs/rockchip-dr-g/images/bilingual-p012-3.webp)

CPU 高(PDF 12)

#### 3.2.5 設定 DDR レベル {#325-set-ddr-levels}

```sh
dr-g -sys-set ddr low
dr-g -sys-set ddr mid
dr-g -sys-set ddr high
```

DDRネック診断では、CPUとGPUを最大周波数に設定し、アプリケーション動作を比較するために、周波数テーブルの低域、中または高DDRエントリを選択します。

![DDR の低(PDF 13)](/docs/rockchip-dr-g/images/bilingual-p013-1.webp)

DDR の低(PDF 13)

![DDRミドル(PDF 13)](/docs/rockchip-dr-g/images/bilingual-p013-2.webp)

DDRミドル(PDF 13)

![DDR ハイ(PDF 14)](/docs/rockchip-dr-g/images/bilingual-p014-1.webp)

DDR ハイ(PDF 14)

#### 3.2.6 頻度スケールを貯えて下さい {#326-restore-frequency-scaling}

```sh
dr-g -sys-set reset
```

CPU、DDR、GPU のシステム周波数スケーリングを復元し、熱制御を再有効化します。

![再ストアスケーリング(PDF 14)](/docs/rockchip-dr-g/images/bilingual-p014-2.webp)

再ストアスケーリング(PDF 14)

### 3.3 バス優先 {#33-bus-priority}

#### 3.3.1 クエリ {#331-query}

```sh
dr-g -io-qos get
```

バス優先度と、その後の設定のための番号付きの名前テーブルを印刷します。

![重要度(PDF 15)](/docs/rockchip-dr-g/images/bilingual-p015-1.webp)

重要度(PDF 15)

#### 3.3.2 セット {#332-set}

対応するテーブル項目を選択します。 `pri_num`は`0~3`です。 `io_qos set SUCCESS !!!` の成功プリント。

```sh
dr-g -io-qos set
dr-g -io-qos set 4 1
dr-g -io-qos set 1 2
dr-g -io-qos set 0 1
```

第一号の項目は1および`[1]`に2.に`[4]`を置きました 第3コマンド`set 0 1`は、`[0]`が0に設定されているというソースコメントと競合します。 両方とも保持されます。実行前に実際のツールヘルプに対して検証します。

![優先順位(PDF 16)](/docs/rockchip-dr-g/images/bilingual-p016-1.webp)

優先順位(PDF 16)

### 3.4 RGA自動テスト {#34-rga-automatic-tests}

#### 3.4.1 情報 {#341-information}

```sh
dr-g -rga info
```

RGAバージョン、サポートされているハードウェアフォーマット、スケーリング係数、および最大入力/出力解像度を印刷します。

![RGA情報(PDF 16)](/docs/rockchip-dr-g/images/bilingual-p016-2.webp)

RGA情報(PDF 16)

#### 3.4.2 自己テスト {#342-self-test}

```sh
dr-g -rga test
```

変換、スケーリング、回転、および構成をサポートされているフォーマットでテストし、結果CRCsを保存したCRCを比較します。 ソースは、システムRGAの問題の徴候として不一致を扱います。

![RGA 自己テスト(PDF 17)](/docs/rockchip-dr-g/images/bilingual-p017-1.webp)

RGA 自己テスト(PDF 17)

#### 3.4.3 効率 {#343-efficiency}

```sh
dr-g -rga perf
```

DDR周波数とRGAのアークを使用して、720p、1080p、および4kの理論的な時間を計算し、測定された時間を期待に対して比較します。

![RGAの効率性(PDF 17)](/docs/rockchip-dr-g/images/bilingual-p017-2.webp)

RGAの効率性(PDF 17)

#### 3.4.4 デモ {#344-demo}

パラメータはRGA操作を選択します。ソースと宛先データはデータディレクトリにあります。 `-rga demo`の後の変数ひもはスペースなしで、contiiguousである必要があります。

```sh
dr-g -rga demo
dr-g -rga demo sw1280sh720sf0dw1280dh720df0rt2sx0sy0dx0dy0
```

![RGA ソースデータ(PDF 18)](/docs/rockchip-dr-g/images/bilingual-p018-1.webp)

RGA ソースデータ(PDF 18)

![RGA 宛先データ (PDF 18)](/docs/rockchip-dr-g/images/bilingual-p018-2.webp)

RGA 宛先データ (PDF 18)

パラメータテーブル(ソースのスペル`alpah`とblit値105 / 405は、その半径を推論することなく保存されます):

| アルファ | ブリット | 計算式 |
|---|---|---|
| ビード1 | 105 | `src + dst*(1-alpha)` |
| ビード2 | 405 | `src*alpha + dst*(1-alpha)` |

| パラメータ | 回転数 |
|---|---|
| rt1の特長 | 回転 90 |
| rt2の特長 | 回転180 |
| rt3の特長 | 回転270 |
| rt4の特長 | mirrorH |
| rt5の特長 | mirrorV |

| パラメータ | フォーマット |
|---|---|
| sf0の特長 | RGBA8888 |
| sf1の特長 | RGBX8888 |
| sf2の特長 | BGRA8888 |
| sf3の特長 | RGB888 |
| sf4の特長 | RGB565 |
| sf5の特長 | NV12 |
| sf6の特長 | NV21 |
| sf7の特長 | YV12 |
| sf8の特長 | YV21 |
| sf9の特長 | NV16 |
| sf10の特長 | NV61 |
| sf11の特長 | YV16 |
| sf12の特長 | YV61 |

180°回転する`/data/in0w1280-h720-rgba8888.bin`を`/data/out0w1280-h720-rgba8888.bin`に回転させる例です。 検査用データをビューアで引き出す。 スクリーンショットは、対応する`out0w1280-h720-rgba8888.bin`パスを表示します。

![RGA出力ログ(PDF 19)](/docs/rockchip-dr-g/images/bilingual-p019-1.webp)

RGA出力ログ(PDF 19)

![RGA回転結果(PDF 20)](/assets/localized/figures/en/cbe433a663ba92881fd1.webp)

RGA回転結果(PDF 20)

### 3.5 GPU自動テスト {#35-gpu-automatic-tests}

#### 3.5.1 最高の負荷 {#351-maximum-load}

```sh
dr-g -gpu max-load
dr-g -gpu max-load 100
dr-g -gpu max-load-bg
```

秒単位で時間:100はおよそ100%の負荷、老化するか、またはシステム負荷テストのために100秒間動かします。 `max-load-bg`は、フォアグラウンドイメージを変更することなくバックグラウンドで実行されます。他の動作は`max-load`と一致します。 一部のソースコードは、`max-load` を `max -load` に分割します。同じページの連続例では、結合されたパラメータが確立されます。

![GPU最大負荷(PDF 20)](/docs/rockchip-dr-g/images/bilingual-p020-2.webp)

GPU最大負荷(PDF 20)

#### 3.5.2 最高のフレーム率 {#352-maximum-frame-rate}

```sh
dr-g -gpu max-fps
```

シェルは、現在のシステムでGPUアプリケーションの最大フレームレートを表示します。 ソースは、60fpsから大きく異なる場合は、設定を更新してチェックするように装備しています。 これは、すべての表示が60Hzを使用する要件ではなく、ソースのテストコンテキストです。

![GPU最大フレームレート(PDF 21)](/docs/rockchip-dr-g/images/bilingual-p021-1.webp)

GPU最大フレームレート(PDF 21)

#### 3.5.3 パフォーマンス {#353-performance}

```sh
dr-g -sys-set perf
dr-g -gpu perf
```

設定された CPU/DDR/GPU を最大周波数にテストする前に。 試験は、経過したプラットフォームの参照時間と、ソースは、GPUのパフォーマンスを過小評価した上で、上記の基準よりも10%以上時間を占めています。

![GPU のパフォーマンス(PDF 21)](/docs/rockchip-dr-g/images/bilingual-p021-2.webp)

GPU のパフォーマンス(PDF 21)

#### 3.5.4 GLESバージョンのサポート {#354-gles-version-support}

```sh
dr-g -gpu gles11
```

![GLES 1.1 (PDF 22)](/docs/rockchip-dr-g/images/bilingual-p022-1.webp)

GLES 1.1 (PDF 22)

```sh
dr-g -gpu gles20
```

![GLES 2.0 (PDF 22) の](/docs/rockchip-dr-g/images/bilingual-p022-2.webp)

GLES 2.0 (PDF 22) の

```sh
dr-g -gpu gles30
```

![GLES 3.0(PDF 22)](/docs/rockchip-dr-g/images/bilingual-p022-3.webp)

GLES 3.0(PDF 22)

シェルが GLES 1.1、2.0、3.0 の EGL 情報を出力した後に、 gles11 段落は、1.1 見出しとコマンドと対立して成功した "GLES1.0" と述べています。 実際の出力に対して確認するソースの不透明度です。

#### 3.5.5 のOpenCL {#355-opencl}

```sh
dr-g -cl
```

ソースは、長いダッシュで`dr-g –cl`をタイプします。ターミナルスクリーンショットは、ASCII `-cl`を確立します。 `OpenCL test OK !`は、プラットフォームがオープンソースのOpenCLサポートテストを通過していることを示しています。

![試験(PDF 23)](/docs/rockchip-dr-g/images/bilingual-p023-1.webp)

試験(PDF 23)

#### 3.5.6 バルカン {#356-vulkan}

```sh
dr-g -vk info
```

Vulkanバージョンを印刷し、拡張機能と機能をサポートしました。

![ヴァルカン情報(PDF 23)](/docs/rockchip-dr-g/images/bilingual-p023-2.webp)

ヴァルカン情報(PDF 23)

```sh
dr-g -vk test
```

シンプルな三角形を引く。 可視三角形と`vulkan test ok`は、Vulkanドライバ環境がこのテストを通過していることを示しています。

![脆弱性試験結果(PDF 23)](/docs/rockchip-dr-g/images/bilingual-p023-3.webp)

脆弱性試験結果(PDF 23)

### 3.6 VOP自動テスト {#36-vop-automatic-tests}

#### 3.6.1 最高のDDRの負荷 {#361-maximum-ddr-load}

```sh
dr-g -vop -c chip-type
```

VOP の設定と DDR の読み込みを増加させ、プリセット DDR 条件下で正しい画像出力をテストします。 `chip-type`:`rk3399`、`rk3326`、`rk3368`、`rk3328`、`rk3288`、`rk3128`、`rk3188`。 このパラメータリストは §2.1 と異なる。それはより広いプラットフォームのサポートを確立しません。

![VOP最大負荷(PDF 24)](/docs/rockchip-dr-g/images/bilingual-p024-1.webp)

VOP最大負荷(PDF 24)

#### 3.6.2 VOPデモ {#362-vop-demo}

パラメータは、選択した`win_id`、エイドパネルデバッグ用の画像出力を設定します。 シンタックスと例:

```sh
dr-g -vop -w <win_id>@<crtc_id>:<src_left>,<src_top>,<src_w>,<src_h>:<dst_left>,<dst_top>,<dst_w>,<dst_h>[#zpos][@<format>]
dr-g -vop -w 0@0:0,0,1536,2048:0,0,1536,2048#1@AR24 -f 1536x2048@AR24
```

![VOPソース(PDF 25)](/docs/rockchip-dr-g/images/bilingual-p025-1.webp)

VOPソース(PDF 25)

![VOP の宛先 (PDF 25)](/docs/rockchip-dr-g/images/bilingual-p025-2.webp)

VOP の宛先 (PDF 25)

### 3.7 自動ログ検出 {#37-automatic-log-detection}

#### 3.7.1 現在のログ {#371-current-logs}

```sh
dr-g -log-ans
```

定義済みのエラールールに対して現在のログカットデータを一致させ、警告を上げ、マッチの変更を提案します。 ルールを事前に準備することで、ツールは関連する行を直接印刷し、複雑なログから検索するマニュアルを削減することができます。

![ログ解析(PDF 26)](/docs/rockchip-dr-g/images/bilingual-p026-1.webp)

ログ解析(PDF 26)

#### 3.7.2 XMLルール {#372-xml-rules}

`log_id`は、ルールログIDです。 `match_str`は、マッチング文字列です。 `advice`は推奨アクションです。

![オリジナルXMLルール(PDF 26)](/docs/rockchip-dr-g/images/bilingual-p026-2.webp)

オリジナルXMLルール(PDF 26)

```sh
<collection instructions="This is the rule of log analysis">
<rule>
  <log_id>1</log_id>
  <match_str>Kernel module may not have been loaded</match_str>
  <advice>此报错是由于kernel以module的形式加载mali驱动，且加载失败了，/dev/mali0节点并未被生成。建议：检查/system/lib/module下是否有该模块的.ko文件。或采用build_in的方式编译该驱动。</advice>
</rule>
<rule>
  <log_id>2</log_id>
  <match_str>Runtime and build version of gralloc private structure does not match for handle</match_str>
  <advice>Gralloc版本与预期版本对不上。建议：请同步SDK对应匹配的Gralloc版本。</advice>
</rule>
<rule>
  <log_id>3</log_id>
  <match_str>Failed to set damage region on surface</match_str>
  <advice>此报错多发生在安卓8.1系统，是hwui框架代码，在abandon之后，无返回直接报fatal导致的。可以参考redmine:189373</advice>
</rule>
<rule>
  <log_id>4</log_id>
  <match_str>beginning of crash</match_str>
  <advice>发现有Android Crash信息，可以搜索关键字：beginning of crash定位，查看堆栈</advice>
</rule>
</collection>
```

スクリーンショットXMLは、元の中国語のアドバイスフィールドを保持し、コピー可能なテキストとして書き出されます。 ルールは、Maliモジュールをチェックするか、またはそれをビルドします。SDKマッチングのGrablocを同期させます。 放棄後のAndroid8.1 hwuiの致命的なため、redmine:189373を参照してください。 スタックのクラッシュの検索始まり。

{% endraw %}
