---
title: RK3588 Vsyncの調節:VOP、DSC、DSIおよびeDP VRR
description: RK3588 スキャンのタイミング、VFP/HFP/dclk 方法、120/60fps の例および DPCD/EDID VRR 制約。
translation_key: 054-rockchip-vsync-adjust
slug: 054-rockchip-vsync-adjust
lang: ja
date: '2026-10-16'
author: ArmSoM 編集部 · Rockchip 資料に基づく
category: media
products: []
tags:
- RK3588
- 垂直同期
- VRR
- DSI
- eDP
- DSC
keywords: ArmSoMのRockchipRK3588 Vsync VRR DSI eDP
excerpt: RK3588 スキャンのタイミング、VFP/HFP/dclk 方法、120/60fps の例および DPCD/EDID VRR 制約。
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

# RK3588 Vsyncの調節:VOP、DSC、DSIおよびeDP VRR

これは、ソースによって指定されたLinuxカーネル 5.10 用のRockchip RK3588 プラットフォームのリファレンスです。ArmSoM プロジェクトでは、ボード SoC の確認、露出したディスプレイインターフェイス、パネル/ブリッジ VRR 機能と SDK/BSP パッチを確認します。これは、すべてのArmSoM ボードのサポートを確立しません。ArmSoM ハードウェア検証は実行されません。ログ、波形、写真、テストの説明はソース例です。

出典: Rockchip_RK3588_Developer_Guide_Vsync_Adjust_CN.pdf、V1.2.0、11 ページ。中国語のオリジナルのみが提供されました。 3 つの記事はすべて元の数値を使用しています。英語とロシア語は本文全体を翻訳し、キャプション/代替テキストをローカライズし、図内の元のラベルを保持します。

[編集メモ](/docs/rockchip-vsync-adjust/EDITORIAL-NOTES.md) · [ArmSoM ドキュメント](https://docs.armsom.org/) · [Rockchip](https://www.rock-chips.com/)

## 1. . スキャンのタイミング {#1-scan-timing}

フレームは通常、以下に示すスキャン タイミングを使用して画面に送信されます。

![スキャンのタイミングおよび活動的な表示区域](/docs/rockchip-vsync-adjust/assets/cn-p4-1.webp)

*スキャンタイミングとアクティブな表示領域*

各行は、hsync、hback porch、hactive、hfront porch で構成されます。各フレームは、vsync、vback ポーチ、vactive、および vfront ポーチで構成されます。

htotal は次のように定義されます。

```text
htotal = hsync + hbackporch + hactive + hfrontporch
```

vtotal は次のように定義されます。

```text
vtotal = vsync + vbackporch + vactive + vfrontporch
```

ピクセルクロックpixel_clkとリフレッシュレートfpsでスキャン出力のために、次の関係は保持しなければなりません:

```text
pixel_clk = htotal * vtotal * fps
```

スキャン図は、1つのVsync期間が1/fpsと等しいことを示しています。 Vsync 期間を変更すると、ピクセルクロック、htotal、vtotal を変更することで、fps を変更できることを意味します。 固定決断のため、

hactive と vactive は変更されません。 htotal 内では、hbank (hsync + hback porch + hfront porch) のみを調整できます。 vtotal 内では、vbank (vsync + vback porch + vfront ポーチ) のみを調整できます。

ソースで遭遇したパネルの場合、hbankの調整は一般的にHFP(フロントポーチ)を調整することを意味しますが、vbankの調整はVFP(フロントポーチ)を調整することを意味します。 RK3588では、ピクセルクロック調整はdclkレート調整に対応しています。

Vsync 周期調整に関する以下の説明では、VFP、HFP、および dclk レートのみを取り上げます。

## 2. . ディスプレイパス {#2-display-paths}

RK3588表示パスは以下の通りです。

![RK3588の表示道および任意DSC](/docs/rockchip-vsync-adjust/assets/cn-p5-1.webp)

*RK3588の表示道および任意DSC*

HDMI、DSI、DP、eDP出力に対応。HDMI、DSI出力はDSCが使えます。DSIやHDMIのVsync-period調整を評価する場合は、DSC対応とDSC対応の動作を別途検討してください。

## 3. . VOPの調節 {#3-vop-adjustment}

RK3588 VOPレジスタはVFP、HFPまたはdclkレートを調整することができます。 VFPの変更は、すぐにまたはフレーム境界で効果を取るように構成することができます。 HFPとdclk率の変更は、フレーム境界でのみ効果を取ることができます。

dclk レートによる Vsync 期間の変更には、次の制限があります。

1\. VP0とVP2のみ、dclkソースを切り替えてVsync期間を変更できます。

2\. VP0はdclk0とdclk1の間で切り替えることができます。 VP2はdclk2とdclk1の間で切り替えることができます。

![VP0/VP2のためのdclkの源の転換](/docs/rockchip-vsync-adjust/assets/cn-p5-2.webp)

※VP0/VP2*用dclkソース切り替え

例えば、VP2 に接続された DSI は、ダイナミックな 120/60fps の切り替えを実装できます。 その解像度情報は:

```text
console:/ # cat /sys/kernel/debug/dri/0/summary
Video Port0: DISABLED
Video Port1: DISABLED

Video Port2: ACTIVE
   Connector: DSI-1
      bus_format[1018]: RGB101010_1X30
      overlay_mode[0] output_mode[f] color_space[0], eotf:0
   Display mode: 3024x2016p120
      clk[1187744] real_clk[1187744] type[48] flag[a]
      H: 3024 4416 4432 4532
      V: 2016 2042 2044 2184
   Variable refresh rate info:
      Min refresh rate: 60
      Max refresh rate: 120
      Current refresh rate: 60

      Type: DCLK
      Current pixel clock:593872
   Cluster1-win0: ACTIVE
      win_id: 2
      format: AB24 little-endian (0x34324241)[AFBC] SDR[0] color_space[0]
glb_alpha[0xff]
      rotate: xmirror: 0 ymirror: 0 rotate_90: 0 rotate_270: 0
      csc: y2r[0] r2y[0] csc mode[0]
      zpos: 0
      src: pos[0, 0] rect[3024 x 2016]
      dst: pos[0, 0] rect[3024 x 2016]
      buf[0]: addr: 0x00000000ef7b9000 pitch: 12096 offset: 0
Video Port3: DISABLED
```

120/60fps 切り替えの場合は、dclk1 と dclk2 の両方を v0pll に接続します。それらの周波数は 2 倍異なり、親 PLL を安定に保ちながら正確な除算が可能になります。クロックの関係は次のとおりです。

```text
cat /sys/kernel/debug/clk/clk_summary

...

   pll_v0pll          1  1  0 1187743988 0 0  50000
     v0pll            2  2  0 1187743988 0 0  50000
       dclk_vop2_src  1  2  0  296935997 0 0  50000
         dclk_vop2    1  2  0  296935997 0 0  50000
       dclk_vop1_src  1  2  0  148467999 0 0  50000
         dclk_vop1    1  2  0  148467999 0 0  50000
...
```

## 4. . DSC調整 {#4-dsc-adjustment}

DSC は VFP と HFP の調整をサポートしていますが、両方ともすぐにのみ有効になります。 DSC モードは、dclk 調整後に VOP によって提供されるタイミングも受け入れます。

## 5. .. DSI調整 {#5-dsi-adjustment}

DSI レジスタの変更は、VFP と HFP の両方を含めてすぐに有効になります。 DSI には手動計算モードと自動計算モードがあります。自動計算モードでは、コントローラは、ビデオ モードのフレーム タイミングを満たすために、IPI および PPI インターフェイスから必要なすべての情報とタイミング パラメータを抽出します。 IPI フレームは動的に変化する可能性があり、コントローラーは出力フレームを適応させます。したがって、DSI は、DSI レジスタを再構成することなく、受信した VOP タイミングに合わせて PHY 出力を自動的に調整できます。サポートされる調整方法はモードによって異なります。

### 5.1 VFP調整 {#51-vfp-adjustment}

DSI は、VFP を調整することで Vsync 周期を変更できます。

手動モードでは、Vsync 割り込みが到着すると、VOP、DSC (有効な場合)、および DSI の VFP レジスタが即時に変更されます。これにより、現在のフレームの VFP が変更されます。 DSI レジスタ制限により、VFP は最大 1023 に制限されます。

より大きな VFP を取得するには、VOP と DSC (DSC 圧縮が使用されている場合) の VFP レジスタのみを変更できます。ただし、DSI VFP を変更しないままにすると、次に示すように、VFP 中のパケット送信に影響します。

![ソース波形: DSI VFPが変更されていないときに同期パケットを欠落させる](/docs/rockchip-vsync-adjust/assets/cn-p7-1.webp)

*ソース波形: DSI VFP が変更されていない場合に同期パケットが失われる*

同期パケットが欠落しています。パネルがこの波形を受け入れない場合、表示異常が発生する可能性があります。したがって、DSI VFP を未設定のままにすることはお勧めできません。

自動計算モードでは、VOP と DSC (有効な場合) のみを変更する必要があり、Vsync 割り込みが到着すると即座に反映されます。 DSI VFP は依然として 1023 に制限されています。

### 5.2 HFP調整 {#52-hfp-adjustment}

DSC HFP レジスタの構成による動的フレーム レートの実装のリスク:

DSC タイミング レジスタは、VOP のフレーム境界メカニズムとは異なり、すぐに有効になります。フレームの終わりに DSC レジスタを変更すると、現在のフレーム タイミングが乱れ、フレーム時間エラーが発生します。 DSC ビデオ モードでは、VOP と DSC のスキャン タイミングが可能な限り一致する必要があります。そうしないと、内部 DSC バッファがオーバーフローします。

次の異常な MIPI DPHY 波形は、データが送信されていない DSC エラーを示しています。

![DSC エラー後の MIPI DPHY データ伝送なし](/docs/rockchip-vsync-adjust/assets/cn-p8-1.webp)

*DSC エラー後に MIPI DPHY データ送信が行われない*

マニュアルモードでは、RK3588 DSIは現在、HFPを介してVsyncを変更することはできません。 ソースのローカルDSCモードテストは、以下に示すディスプレイ異常を生成しました。 これはArmSoMテストではありません。

![DSCモードのHFP調整後のディスプレイ異常のソース写真](/docs/rockchip-vsync-adjust/assets/cn-p8-2.webp)

*DSC モードでの HFP 調整後の表示異常のソース写真*

DSC を使用しない自動計算モードでは、VOP HFP のみを変更する必要があり、DSI はこの方法をサポートしています。 DSC を有効にすると、VOP レジスタと DSC レジスタの両方を変更する必要がありますが、HFP の変更が同じ回線で有効になるという保証はありません。したがって、その場合、HFP 調整はサポートされません。

### 5.3 dclk レートの調整 {#53-dclk-rate-adjustment}

手動モードでは、VOP dclk レート調整による Vsync 期間の変更はサポートされていません。

自動計算モードは、DSC が有効かどうかに関係なく、dclk レートによる Vsync 期間調整をサポートします。 DSI コントローラーは出力を自動的に調整します。

以下の赤い四角形の 2 つの 120/60fps タイミング セット A/B は、フレーム レートの切り替えを示しています。

![2つの120/60fpsのタイミング セット;赤い長方形:10ビット3.75x A/B](/assets/localized/figures/en/e0cbcf9e1830503be9a4.webp)

* 2 つの 120/60fps タイミング セット;赤い長方形: 10 ビット 3.75x A/B*

| パラメータ | ユニット | 10ビット3xA | 10 ビット 3x B | 10 ビット 3.75x A | 10 ビット 3.75x B |
| --- | --- | --- | --- | --- | --- |
| タイミング | 120(FPP)+60(フィンガー) | A | B | A | B |
| フレームレート | Hz | 120 | 60 | 120 | 60 |
| VSA | ライン | 2 | 2 | 2 | 2 |
| VBP | ライン | 140 | 140 | 140 | 140 |
| ヴァドル | ライン | 2016 | 2016 | 2016 | 2016 |
| VFP | ライン | 26 | 26 | 26 | 26 |
| HAS | ピクセル | 10 | 10 | 10 | 10 |
| HBP | ピクセル | 20 | 306 | 38 | 332 |
| ハドル | ピクセル | 3024 | 3024 | 3024 | 3024 |
| HFP | ピクセル | 30 | 308 | 38 | 334 |
| MIPI速度 | Mbps | 1108 | 1108 | 928 | 928 |
| インターフェース | MIPI | Dphy 2ポート 8レーン+DSC | Dphy 2ポート 8レーン+DSC | Dphy 2ポート 8レーン+DSC | Dphy 2ポート 8レーン+DSC |

#### 5.3.1 dclk レートによるフレーム切り替えの詳細 {#531-details-of-frame-switching-through-dclk-rate}

下図の赤い信号は、パネル IC 内でデコードされた HSYNC 情報を表します。 dclk ベースのフレーム レートの変更は、フレーム境界で有効になります。遷移時、前のフレームから 26 VFP ラインをカウントした後、パネルは VSYNC を予期し、その後 DATA の前に 140+2 ラインの VBP+VSA が続きます。パネル IC は、VSYNC 後の最初の 4 ラインの平均幅と遷移時間を使用して、フレーム レートの切り替えを決定します。

![ソース60→120fpsの波形。緑色ラベルは内部HSYNC、hsyncごとの1つ、前フレームの26行、データの前に142行、および4行にわたる線幅を意味します。](/docs/rockchip-vsync-adjust/assets/cn-p9-2.webp)

※ソース60→120fps波形。緑色のラベルは、内部 HSYNC、Hsync ごとに 1 つのトグル、前のフレームの 26 ライン、DATA の前の 142 ライン、および 4 ラインにわたる平均ライン幅を識別します。*

#### 5.3.2 120fps から 60fps へ {#532-from-120fps-to-60fps}

![120→60fps: 実際の外部周波数スイッチおよび内部ICによって検出されるスイッチ](/docs/rockchip-vsync-adjust/assets/cn-p10-1.webp)

*120→60fps: 実際の外部周波数スイッチと内部 IC によって検出されたスイッチ*

#### 5.3.3 60fps から 120fps へ {#533-from-60fps-to-120fps}

![60→120fps: 実際の外部周波数スイッチと内部ICによって検出されたスイッチ](/docs/rockchip-vsync-adjust/assets/cn-p10-2.webp)

*60→120fps:実際の外部周波数スイッチと内部ICによって検出されたスイッチ*

## 6. eDP/DPの調節 {#6-edpdp-adjustment}

eDP および DP の VRR は、コントローラーや関連する DPCD/EDID の説明からのサポートが必要です。eDP/DP VRR サポートも Adaptive-Sync と呼ばれています。

### 6.1 DPCD VRR のサポート {#61-dpcd-vrr-support}

MSAパケットは、Sink が動画ストリームのタイミングを再構築するタイミング情報が含まれています。 これらのタイミングパラメータは静的なビデオのタイミングのために意図されます。 ストリームタイミングが動的に変化する場合、Sink は MSA のタイミング情報を使用できません。 ソースは、Sink がシームレスなタイミング変更(VRR)をサポートするかどうかを判断するために、DOWN_STREAM_PORT_COUNT (DPCD アドレス 00006h, bit6) で MSA_TIMING_PAR_IGNORED を読みます。 対応する

ソースは、この機能を必要とします, ソーステキストは、DOWNSPREAD_CTRLのMSA_TIMING_PAR_IGNORE_ENを参照します (DPCDアドレス00107h, bit7); Sinkは、以下に示すMSAパラメータを無視します. 元の文は、正確な書き込み操作/値を省略します; これは、ここでは、推論によって供給されていません.

![無視される可能性のあるMSAタイミングパラメータの元のテーブル](/docs/rockchip-vsync-adjust/assets/cn-p11-1.webp)

*無視できる MSA タイミング パラメータの元の表*

| H合計[15:0] | Hスタート[15:0] | HSyncPolarity (HSP) | HSyncWidth[14:0] (HSW) |
| --- | --- | --- | --- |
| V合計[15:0] | VStart[15:0] | VSyncPolarity (VSP) | VSyncWidth[14:0] (VSW) |

### 6.2 EDID VRR サポート {#62-edid-vrr-support}

EDID は、次に示すように、VRR サポートを記述する表示範囲制限記述子を定義します。

![元の表示範囲は記述子のexcerptを限ります;後バイトは源イメージの底で十分に見られません](/docs/rockchip-vsync-adjust/assets/cn-p11-2.webp)

*オリジナルの表示範囲制限記述子の抜粋。後のバイトはソース画像の下部に完全には表示されません*

| バイト | 値/ビット | 説明 |
| --- | --- | --- |
| 0, 1 | (00 00)h | この 18 バイトの記述子を表示記述子として識別します。 |
| 2 | 00h | 予約済み: 表示記述子として使用する場合は 00h に設定します。 |
| 3 | FDh | 表示範囲制限記述子タグ。 |
| 4 | ビット 7 6 5 4 3 2 1 0 | 範囲オフセットフラグを表示します。 |
| 4 | 0000 --00 | 垂直レート オフセットはゼロです。 |
| 4 | 0000 --10 | 最大垂直レート +255 Hz;最低限は変わらず。 |
| 4 | 0000 --11 | 最大および最小垂直レート +255 Hz。 |
| 4 | 0000 00-- | 水平方向のレート オフセットはゼロです。 |
| 4 | 0000 10-- | 最大水平レート +255 kHz; 最小変更。 |
| 4 | 0000 11-- | 最大および最小水平方向速度 +255 kHz。 |
| 4 | 01h、04h→07h、09h、0Dh、10h→FFh | 予約済み。使用しないでください。オリジナルでは、0Dh と 10h の間の区切り文字が省略されています。値は保持されます。 |
| 5 | 01h→FFh | 最小垂直レート (インターレースのフィールド レート) |
| 5 | バイト 4、ビット 1、0 ≠ 11 | 整数バイナリコード化レート、範囲 1 Hz ～ 255 Hz |
| 5 | バイト 4、ビット 1、0 = 11 | 整数バイナリコード化レート、範囲 256 Hz ～ 510 Hz |
| 5 | 00h | 予約済み。使用しないでください。 |
| 6 | 01h→FFh | 最大垂直レート（インターレースのフィールドレート） |
| 6 | バイト 4、ビット 1 ≠ 1 | 整数バイナリコード化レート、範囲 1 Hz ～ 255 Hz |
| 6 | バイト 4、ビット 1 = 1 | 整数バイナリコード化レート、範囲 256 Hz ～ 510 Hz |
| 6 | 注記 | 最小レートは最大レート以下である必要があります。 |
| 6 | 00h | 予約済み。使用しないでください。 |
| 7 | 01h→FFh | 最小水平速度 |
| 7 | バイト 4、ビット 3、2 ≠ 11 | 整数バイナリーコードレート、範囲 1 kHz _ 255 kHz |
| 7 | バイト 4、ビット 3、2 = 11 | 整数バイナリーコードレート、範囲256 kHz _ 510 kHz |
| 7 | 00h | 予約済み。使用しないでください。 |
| 8 | 01h→FFh | 最大水平速度 |
| 8 | バイト 4、ビット 3 ≠ 1 | 整数バイナリーコードレート、範囲 1 kHz _ 255 kHz |
| 8 | バイト 4、ビット 3 = 1 | 整数バイナリーコードレート、範囲256 kHz _ 510 kHz |
| 8 | 注記 | 最小レートは最大レート以下である必要があります。 |
| 8 | 00h | 予約済み。使用しないでください。 |

この記述子は、サポートされる VRR 範囲を指定します。

EDID タイミング定義が最小の vblank と hblank を使用するソースの状態。 例えば、EDIDが30〜100HzのVRR範囲を付与する場合、60Hzフレームレートでタイミングを合わせる

は 30 ～ 60 Hz の VRR をサポートしますが、24 Hz のタイミングは VRR をサポートしません。指定された VRR 範囲内でより低いフレーム レートに到達するには、vbank を拡張します。

### 6.3 eDP VRRの調節 {#63-edp-vrr-adjustment}

eDPはVFPによるVsyncの調整をサポートしています。VOP VFPだけが変更される必要があります。eDP DTSでアナログ、強制流validを設定し、eDPが自動的にVOPによって送信されたタイミングに適応するようにします。

eDPパネルはEDIDをサポートしていない場合があります。その場合は、DTSでサポートされているVRR範囲を定義します。

{% endraw %}
