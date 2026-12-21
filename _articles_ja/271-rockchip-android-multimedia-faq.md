---
title: RockchipAndroidマルチメディアFAQ:コーデック、パフォーマンス、アプリケーション
description: RockchipAndroidマルチメディアFAQ:コーデック、パフォーマンス、アプリケーション
excerpt: RockchipAndroidマルチメディアFAQ:コーデック、パフォーマンス、アプリケーション
translation_key: 271-rockchip-android-multimedia-faq
slug: 271-rockchip-android-multimedia-faq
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

中国のRK-PC-YF-310 V1.0.2の完全な技術的な内容。 概要は、Linux4.19/5.10 をリストします。 ボディは Linux4.4 と Android7.1–12 ブランチもカバーしています。 ソース内のすべてのチップは、すべてのArmSoMボードのサポートを確立しません。 ハードウェアテストなしでSoC、SDK/BSP、カーネルおよびメディアコンポーネントを一致させて下さい;プラットホームの参照だけ、。 中国語の翻訳は、英語PDFが提供されていないため、中国語の翻訳は必須です。 仕様/性能は、ArmSoM測定ではなく、ソース値です。

## 1 一般メディア {#1-general-media}

### 1.1 再生バックの失敗 {#11-playback-failure}

#### 1.1.1 仕様 {#111-specifications}

Windows/Linux で MediaInfo を使用して、コーデック、解像度、ビットレート、スキャンタイプ、ビット深さを調べます。 データシート/Codec Benchmark を比較し、チップ機能の必要な参照; 不足している場合はサプライヤーからそれらを入手してください。

![出典図1、PDFページ3(中国語PDF)](/docs/rockchip-android-multimedia-faq/images/pdf-p03-1.webp)

出典図1、PDFページ3(中国語PDF)

#### 1.1.2 フォーマットのライセンス {#112-format-licensing}

ソースは、プラットフォームのオムツオーディオmlp、ac3、eac3、dts、dsp、heaac、その他のDolby関連のフォーマット、およびビデオdivx、xvid、rmvb、vp6、vc1、svq、ISO Blu-rayがライセンス理由で述べています。 現時点での法的アドバイスではなく、SDK のソースを記述します。

### 1.2 機能テーブル {#12-capability-tables}

ソース評価された値が続きます。 重いCPU/DDRの負荷は実際の性能を減らすことができます;これらは普遍的な通貨の保証ではないです。

#### 1.2.1 解読 {#121-decoding}

|SoC|H264|H265|VP9|JPEG|
|---|---|---|---|---|
|RK3588|7680x4320@30f|7680x4320@60f|7680x4320@60f|1920x1080@280f|
|RK3576|4096x2304@60f|4096x2304@60f|4096x2304@60f|3840x2160@90f|
|RK3562|1920x1080@60f|4096x2304@30f|4096x2304@30f|1920x1080@60f|
|RK3528|4096x2304@30f|4096x2304@60f|4096x2304@60f|1920x1080@120f|
|RK356X|4096x2304@30f|4096x2304@60f|4096x2304@60f|1920x1080@80f|
|RK3399|4096x2304@30f|4096x2304@60f|4096x2304@60f|1920x1080@30f|
|RK3328|4096x2304@30f|4096x2304@60f|4096x2304@60f|1920x1080@30f|
|RK3288|3840x2160@30f|4096x2304@60f|N/A|1920x1080@30f|
|RK3358/PX5|4096x2160@25f|4096x2304@60f|N/A|1920x1080@30f|
|RK3326/PX30|1920x1080@60f|1920x1080@60f|N/A|1920x1080@30f|
|RK312X|1920x1080@60f|1920x1080@60f|N/A|1920x1080@30f|

注意: RK3588はまたAVS2 7680x4320@60fおよびAV1 3840x2160@60fを支えます;RK3528はAVS2 4096x2160@60fを支えます。 RK3562はmpeg1/2/4、vp8およびh263を欠きます;他のリストされた破片は1080Pまでそれらを支える。 解読行 RK3358/PX5 は、エンコーディング RK3368/PX5 と異なる; 検証のために保持.

#### 1.2.2 エンコーディング {#122-encoding}

|SoC|H264|H265|VP8|JPEG|
|---|---|---|---|---|
|RK3588|7680x4320@30f|7680x4320@30f|1920x1080@30f|3840x2160@30f|
|RK3576|3840x2160@60f|3840x2160@60f|N/A|3840x2160@160f|
|RK3562|1920x1080@30f|N/A|N/A|N/A|
|RK3528|1920x1080@60f|1920x1080@60f|N/A|3840x2160@30f|
|RK356X|1920x1080@60f|1920x1080@60f|1920x1080@30f|1920x1080@60f|
|RK3399|1920x1080@30f|N/A|1920x1080@30f|1920x1080@30f|
|RK3328|1920x1080@30f|1920x1080@30f|1920x1080@30f|1920x1080@30f|
|RK3288|1920x1080@30f|N/A|1920x1080@30f|1920x1080@30f|
|RK3368/PX5|1920x1080@30f|N/A|1920x1080@30f|1920x1080@30f|
|RK3326/PX30|1920x1080@30f|N/A|1920x1080@30f|1920x1080@30f|
|RK312X|1920x1080@30f|N/A|1920x1080@30f|1920x1080@30f|

### 1.3 VPUの頻度 {#13-vpu-frequency}

VPUは、ハードウェアビデオユニットです。 VPU/DDR の増加はボトルネックを助けるかもしれませんが、過剰なクロックは安定性に影響を及ぼします。統合前のテスト。 DDRリファレンス:SDK RKDocs/common/DDR/Rockchip-Developer-Guide-DDR/

#### 1.3.1 クエリ {#131-query}

cat /d/clk/clk_summary とこれらのノードを使用します。

|SoC|h264_dec|h265_dec|vp9_dec|jpeg_dec|h264_enc|h265_enc|
|---|---|---|---|---|---|---|
|RK3588|アークヴデフ|アークヴデフ|アークヴデフ|jpeg_decoder|カルボテン|カルボテン|
|RK3576|アークヴデフ|アークヴデフ|アークヴデフ|代表取締役|ヴェプ|ヴェプ|
|RK3562|アークヴデフ|アークヴデフ|アークヴデフ|ジュンジュ|カルボテン|×|
|RK3528|アークヴデフ|アークヴデフ|アークヴデフ|jpeg_decoder|カルボテン|カルボテン|
|RK356X|アークヴデフ|アークヴデフ|アークヴデフ|ジュンジュ|カルボテン|カルボテン|
|RK3399|サインイン|サインイン|サインイン|サインイン|サインイン|×|
|RK3328|アークヴデフ|アークヴデフ|アークヴデフ|フィードバック|h264|h265|
|RK3288|サインイン|エルフ|×|×|サインイン|×|
|RK3368/PX5|映像|映像|×|映像|映像|×|
|RK3326/PX30|フィードバック|フィードバック|×|フィードバック|フィードバック|×|
|RK312X|ウォドプ|ウォドプ|×|ウォドプ|ウォドプ|×|

```sh
cat /d/clk/clk_summary | grep rkvdec // <aclk_rkvdec0> <aclk_rkvdec1>
cat /d/clk/clk_summary | grep vcodec // <aclk_vcodec>
cat /d/clk/clk_summary | grep h265 // <aclk_h265>
```

上: RK3588 H264デコード、RK3288 H264デコード、RK3328 H265エンコード。 Source // 注釈はコメントをシェルしません。コマンド部分のみを実行します。

#### 1.3.2 変更 {#132-change}

Linux4.4(Android7.1〜9.0)500M の例; IP の頻度はサポートされていません。

```diff
--- a/drivers/video/rockchip/vcodec/vcodec_service.c
+++ b/drivers/video/rockchip/vcodec/vcodec_service.c
@@ -2307,6 +2307,7 @@ static void vcodec_set_freq_default(struct vpu_service_info
*pservice,
{
enum VPU_FREQ curr = atomic_read(&pservice->freq_status);
+ reg->freq = VPU_FREQ_500M;
if (curr == reg->freq)
return;
```

Linux4.19/5.10(Android10+) は、DTSI または一時ノードを使用します。 ソースイントロは、RK3399「above4K」と述べていますが、しきい値は1920x1088=2088960で、DTSの余分なコンマがいます。 SDK の保存とチェック。通常レートは、上記の閾値、高度なレートの下に適用されます。

```dts
<rk3399.dtsi>
rkvdec: rkvdec@ff660000{
clock-names = "aclk_vcodec", "hclk_vcodec",
"clk_cabac", "clk_core",;
rockchip,normal-rates = <297000000>, <0>,
<297000000>, <297000000>, ;
rockchip,advanced-rates = <500000000>, <0>,
<500000000>, <500000000>;
rockchip,default-max-load = <2088960>; // 1920x1088
};
```

```sh
echo 500000000 > /proc/mpp_service/rkvdec/aclk
echo 500000000 > /proc/mpp_service/rkvdec/clk_core
echo 500000000 > /proc/mpp_service/rkvdec/clk_cabac
```

### 1.4 入力/出力をキャプチャ {#14-capture-inputoutput}

データを保存して、破損/緑色のフレームを分離します。 MediaCodec アプリケーションは、queueInputBuffer の前にエンコーダ/デコーダー入力を保存します。 読み取りエンコードされた出力は、dequeueOutputBuffer の後、および表面なしでのみデコードされた出力。 フレームワークディレクトリを用意し、バージョンで選択します。

```sh
setenforce 0
mkdir /data/video/
```

アンドロイド12 + Codec2:

```sh
setprop vendor.dump.c2.log 0x000000f0
```

Android11 以降 OMX:

```sh
// 解码 dec_in*.bin
setprop vendor.omx.vdec.debug 0x01000000
setprop record_omx_dec_in 1
// 编码 enc_in*.bin enc_out*.bin
setprop vendor.omx.venc.debug 0x03000000
setprop record_omx_enc_in 1
setprop record_omx_enc_out 1
```

/data/video/ が空に滞在する場合、下位レベルのライブラリスイッチを使用します。

```sh
setenforce 0
mkdir /data/video/
setprop mpp_dump_in /data/video/mpp_dec_in.bin
setprop mpp_dump_out /data/video/mpp_dec_out.bin
setprop vendor.mpp_dump_in /data/video/mpp_dec_in.bin
setprop vendor.mpp_dump_out /data/video/mpp_dec_out.bin
setprop mpp_debug 0x600 && setprop vendor.mpp_debug 0x600
```

### 1.5 同時流れ {#15-concurrent-streams}

RK3399 H264 4096x2304@30fps to1080P@30fpsを変換:

```text
(4096x2304x30) / (1920x1088x30) = 4.5
```

ラウンドダウン4; オーバーヘッドは、ストリームカウントで増加します。 ソースのクレーム4 極端な高ビットレート材料を使用してすべての条件下で, しかし、システム負荷はまだ問題; これはArmSoM保証ではありません. RK3588 / RK356X / RK3399/RK3328上のアークvdecは、通常の非高ビットレートH264 / H265/VP9の見積もりを超える可能性があります, 例えば.RK3399 到達することができます8. 平均(1)角フレーム時間、(2)VPU/DDRクロック、3VPUは11.3,(4)DDRチューニングごとに変化します。

```sh
echo 0x0100 > /sys/module/rk_vcodec/parameters/mpp_dev_debug
cat /proc/kmsg
```

上記4.19/5.10(Android10+)、for4.4(Android7.1-9.0):

```sh
echo 0x0100 > /sys/module/rk_vcodec/parameters/debug
cat /proc/kmsg
```

830fps は allow1000/(8*30)≈4.16ms を流します; パイプラインの損失を無視し、ターゲット under4ms/frame を。 不十分な場合は、時計のヘッドルームと再テストを評価します。

```sh
/* VPU 频率 */
$ cat /d/clk/clk_summary | grep vdu <aclk_vdu> rk3399
$ cat /d/clk/clk_summary | grep rkvdec <aclk_rkvdec> rk3588\rk3328\rk356x
/* DDR 频率 */
$ cat /sys/class/devfreq/dmc/cur_freq
```

```sh
echo performance > /sys/class/devfreq/dmc/governor
```

### 1.6 高CPU {#16-high-cpu}

読み書きもCPUを消費します。 狭いプロセス→スレッド→機能。 adb シェルの忙しいボックスの上を実行します。 ソース com.quectel.quecencdectester は 47.8% を使用します。 スレッドを調べる; アプリケーションスレッドはアプリケーション分析、フレームワークスレッドはRedmineに行きます。 ソースのマルチストリームCodecLooperはCPUを支配します。

```sh
adb shell busybox top
top -H -p $(pidof com.quectel.quecencdectester)
```

![出典図1、PDFページ9(中国語PDF)](/docs/rockchip-android-multimedia-faq/images/pdf-p09-2.webp)

出典図1、PDFページ9(中国語PDF)

![出典図2、PDFページ9(中国語PDF)](/docs/rockchip-android-multimedia-faq/images/pdf-p09-3.webp)

出典図2、PDFページ9(中国語PDF)

Android Studio TraceView/Systrace はオプションです。 ソースは、機能の SDK のシンプルパーフを使用します。 PID1349 for10seconds を録音し、次いで報告します:

```sh
simpleperf record -o /sdcard/perf.data -g -p 1349 --duration 10
simpleperf report -i /sdcard/perf.data -g caller > /sdcard/perfdata
```

![出典図1、PDFページ10(中国語PDF)](/docs/rockchip-android-multimedia-faq/images/pdf-p10-4.webp)

出典図1、PDFページ10(中国語PDF)

ソースコードCLooperは、主にlibyuv:X420ToI420の15.31%を使用しています。 BufferMode は、フレームワーク DMA をアプリケーションに出力するコピーします。これは直接消費できません。 Section2.5 は CPU コピーを RGA に置き換えます。 別の場所で同じ分析を適用します。

### 1.7 記憶漏出 {#17-memory-leaks}

OOM/reboot まで利用できる記憶収縮。 以前/後をmeminfoと比較し、継続的に成長するプロセスRSS/PSSは、漏れを示唆しています。

```sh
dumpsys meminfo
showmap $(pidof xxx)
```

地図の一覧マッピング;RSS/PSSはinKです。 dmabufは、コピーのデコード/表示のためのION/DRM/dmaBufferHeapを使用しています。 初期化、破壊および情報変更で割り当て/リリースをチェックしてください。 mallocはalloc /mallocから来ており、 malloc Debugをサポートしています。 /dmabufはDMAを退会します。 mallocまたはaon:scudoはモールドのdenotesoc.oc.oc.

![出典図1、PDFページ11(中国語PDF)](/docs/rockchip-android-multimedia-faq/images/pdf-p11-5.webp)

出典図1、PDFページ11(中国語PDF)

Malloc Debugは、ネイティブリーク、破損、およびフリースを診断します。bionic/libc/malloc_debug/README.mdを参照してください。 myTest の例:

```sh
adb shell stop
adb shell setprop libc.debug.malloc.program myTest
adb shell setprop libc.debug.malloc.options backtrace
adb shell start
#开始测试复现问题...
kill -9 $(pidof myTest)
```

ソーススナップショット /data/local/tmp/backtrace_heap.3302.txt は、例をパースしているときに PID3302 を使用します。実際のファイルを使用してください。 $(OUT) はソース表記です。実行コンテキストを確認します。 out_heapスタックからの漏れを修正しました。

```sh
python development/scripts/native_heapdump_viewer.py --symbols $(OUT)/symbols backtrace_heap.3378.txt > out_heap.txt
```

### 1.8 ハードウェアJPEGデモ {#18-hardware-jpeg-demo}

ネイティブMediaCodecはJPEGを欠いています。MPP JPEGをラップするハードウェア/ロックチップ/libhwjpegを使用します。 MpiJpegEncoder は、画像/MJPEG を含む MpiJpegDecoder のエンコードです。 src の実装、inc ヘッダー、テスト例、readme.txt を参照してください。

## 2 コーデックの問題 {#2-codec-issues}

### 2.1 スタッタ/A-V 同期 {#21-stuttera-v-sync}

displayFPSとカーネルフレームの時間を集める:

```sh
setprop debug.sf.fps 1
logcat -c ;logcat | grep mFps
```

カーネルのタイミングは、1.5:4.19/5.10 で mpp_dev_debug,4.4 でデバッグを使用します。

1. ハードウェアのデコードを検証: アプリはソフトウェアを使用する可能性があります。 ログカットのフォーマット/仕様とプレーヤーの設定を確認してください。 ハードウェアカーネルのタイミングログはハードウェアのデコードを示します。 不在は、ソースワークフローでソフトウェアを示唆しています。
2. 分離/表示:サポートされた源のために、30fpsの30fpsか16ms at60fpsの構成に最初に点を置いて下さい。
3. 更新を点検して下さい:不正確なDTSはHWCの効率を減らします;典型的60fps:

```text

```

```text
clock-frequency = (hactive + hback-porch + hfront-porch + hsync-len) * (vactive + vback-porch + vfrontporch + vsync-len) * fps
```

式のvfrontporchは、一般的なvfront-porchと異なるため、バインディングを確認します。 正しいリフレッシュ、回転、あまりにも多くの表面層とサポートされていないフォーマットをチェックしてください。 エンジニアの構成/HWC ログを収集します。

```sh
dumpsys SurfaceFlinger
adb shell "setprop sys.hwc.log 51"
adb shell "logcat -c ;logcat" > hwc
```

ソースの巻き込み式終了引用は、ASCII.4)エラーフレームログの場合は、入力フレームロスを確認してください。 ダンプ per1.4(ソースは誤ってチャプター4を言います)。 H264ツール:eseye/Vega H264アナライザー、H265:HEVCAnalyzer。 プレビューとPOCをチェックします。入力が有効であるが、ハードウェアのデコードが失敗した場合は、ソースとフルログカットを提出してください。

![出典図1、PDFページ13(中国語PDF)](/docs/rockchip-android-multimedia-faq/images/pdf-p13-6.webp)

出典図1、PDFページ13(中国語PDF)

### 2.2 奇数/モザイク録音 {#22-blurredmosaic-recording}

逆転圧縮は元のデータを失います。 ローカル品質が低いと、toQP1-51 がよく関連します。より小さいと、高品質になります。 QP 限界なしで、より高いビットレートは一般に lowersQP を模倣します。

1. eseye/Vega の per-frameQP のインスペクト。 ソース例16–29. ブロックは40を超えるとぼかし、噛み合い/戦略をチューンする。 モザイク付きNormalQPは入力キャプチャが必要です。
2. ユニバーサルビットレートテーブルなし:highQPの実際の≥targetは、ターゲットが低すぎて増加することを意味します。 実際の<ターゲットは、highQP:BITRATE_MODE_VBR をチェックします。 ターゲットの上の実際のところ:手動tuneQP。

![出典図1、PDFページ14(中国語PDF)](/docs/rockchip-android-multimedia-faq/images/pdf-p14-7.webp)

出典図1、PDFページ14(中国語PDF)

3. ベースラインの代わりに、高プロファイルを試してみてください。 CABACは、同じビットレートで圧縮/品質を向上させます。 アンドロイド12 + supportsQPの限界、Max≤40は助けるかもしれません;qp-i分はIの最低、qp-p-max Pの最高です。 限界はビットレートを上回るかもしれません;出力をモニターして下さい。 アンドロイド11と以前のmodifyMPP。

```cpp
format->setInt32("video-qp-i-min", 10);
format->setInt32("video-qp-i-max", 40);
format->setInt32("video-qp-p-min", 10);
format->setInt32("video-qp-p-max", 40);
```

```diff
diff --git a/mpp/legacy/vpu_api_legacy.cpp b/mpp/legacy/vpu_api_legacy.cpp
index 33d08ccb..b937f0bc 100644
--- a/mpp/legacy/vpu_api_legacy.cpp
+++ b/mpp/legacy/vpu_api_legacy.cpp
@@ -173,9 +173,9 @@ static MPP_RET vpu_api_set_enc_cfg(MppCtx mpp_ctx, MppApi
*mpi, MppEncCfg enc_cf
mpp_enc_cfg_set_s32(enc_cfg, "h264:cabac_idc", 0);
mpp_enc_cfg_set_s32(enc_cfg, "h264:qp_init", is_fix_qp ? qp : -1);
mpp_enc_cfg_set_s32(enc_cfg, "h264:qp_min", is_fix_qp ? qp : 10);
- mpp_enc_cfg_set_s32(enc_cfg, "h264:qp_max", is_fix_qp ? qp : 51);
+ mpp_enc_cfg_set_s32(enc_cfg, "h264:qp_max", is_fix_qp ? qp : 40);
mpp_enc_cfg_set_s32(enc_cfg, "h264:qp_min_i", 10);
- mpp_enc_cfg_set_s32(enc_cfg, "h264:qp_max_i", 51);
+ mpp_enc_cfg_set_s32(enc_cfg, "h264:qp_max_i", 40);
mpp_enc_cfg_set_s32(enc_cfg, "h264:qp_step", 4);
mpp_enc_cfg_set_s32(enc_cfg, "h264:qp_delta_ip", 3);
} break;
```

### 2.3 MediaCodecビットレートオーバーシュート {#23-mediacodec-bitrate-overshoot}

Android12 から、a1080P ターゲットの 1Mbps は、メディアフォーマットが正しい unreasonableQP/bitrate を補正するため、オーバー 4Mbps を生成する可能性があります。 VQApplyは幅、高さ、bpp およびターゲットを、通常幅×高さ×bpp の上の率を上げます使用します。 プロパティでシェーピングを無効にするか、フレームワーク/avのデフォルトを変更します。

```text
D VQApply : minquality/target bitrate raised from 1258291 to 4727808 bps
```

```sh
setprop debug.stagefright.enableshaping 0
```

```diff
diff --git a/media/libstagefright/MediaCodec.cpp
b/media/libstagefright/MediaCodec.cpp
index 382324a91c..dd1dfa062f 100644
--- a/media/libstagefright/MediaCodec.cpp
+++ b/media/libstagefright/MediaCodec.cpp
@@ -2054,7 +2054,7 @@ status_t
MediaCodec::setOnFirstTunnelFrameReadyNotification(const sp<AMessage> &
* MediaFormat Shaping forward declarations
* including the property name we use for control.
*/
-static int enableMediaFormatShapingDefault = 1;
+static int enableMediaFormatShapingDefault = 0;
static const char enableMediaFormatShapingProperty[] =
"debug.stagefright.enableshaping";
static void mapFormat(AString componentName, const sp<AMessage> &format, const
char *kind,
bool reverse);
```

### 2.4 コーデック初期化失敗 {#24-codec-initialization-failure}

再生中、録画、画面キャプチャ、または撮影中、mpp hal xxx init は、通常無効な DTS ノードを意味します。 jpegd は JPEG デコードを識別します。 vdpu は、検査するノードです。 /proc/mpp_service をチェックし、rk3588-evb.dtsi または rk3399-android.dtsi にご相談下さい。

```text

```

```sh
ls -al /proc/mpp_service/
```

```dts
&mpp_srv {
status = "okay";
};
&vdpu {
status = "okay";
};
```

```text
E hal_h264e_vepu541: hal_h264e_vepu541_init mpp_dev_init failed. ret: -1
E mpp_enc_hal: mpp_enc_hal_init hal hal_h264e init failed ret -1
E mpp_enc_hal: mpp_enc_hal_init could not found coding type 7
```

h264e は H.264 エンコーディングの失敗を識別します。vepu を有効にします:

```dts
&mpp_srv {
status = "okay";
};
&vepu {
status = "okay";
};
```

### 2.5 バッファモードの効率 {#25-buffermode-efficiency}

表面がなければ、アプリは出力バッファを必要としますが、フレームワークdmaBufferは直接それに渡すことができません:余分なCPUコピーはフレームの時間およびCPUの使用を、特に既存の負荷の下で増加します。 SurfaceMode は、ゼロコピーを生成し、デコード/表示間直接 dmaBuffer を渡します。 RGAでCPUのコピーを交換すると、負荷と処理時間を削減できます。 [418670](https://redmine.rock-chips.com/issues/418670)を参照してください。

## 3 応用問題 {#3-application-issues}

### 3.1 Kodi/bilibiliはハードウェア解読を欠きます {#31-kodibilibili-misses-hardware-decoding}

Android12+ では、ijkmedia は OMX の先頭にハードウェア名を選択します。,Codec2 c2.rk.avc.decoder を従います。 一時的な OMX.c2.rk.avc.decoder alias は互換性を提供します。 注文アプリも影響を受ける可能性があります。IJKMEDIAログを調べます。 最終的にijkmedia選択を修正します。 ソースは、一時的なパッチがリリースに統合されていないと言います。 [396998](https://redmine.rock-chips.com/issues/396998) を参照してください。

### 3.2 WebViewの失敗/白い端 {#32-webview-failurewhite-edge}

RK3566/3568/3588/3528のAFBCは1080P上の4つの上列を加えます。 ImageReader/NdkImageReader は、サーフェスバッファやホワイトエッジの要求後に作物を称える必要があります。 まず、デフォルトゼロオリジンチェックはバッファを拒否します。フレームワーク/av で返り値を削除します。

```text
E NdkImageReader: Crop left top corner [0, 4] not at origin
```

```diff
diff --git a/media/ndk/NdkImageReader.cpp b/media/ndk/NdkImageReader.cpp
index 067c8f4ae5..6df40cc975 100644
--- a/media/ndk/NdkImageReader.cpp
+++ b/media/ndk/NdkImageReader.cpp
@@ -455,7 +455,7 @@ AImageReader::acquireImageLocked(/*out*/AImage** image,
/*out*/int* acquireFence
Point lt = buffer->mCrop.leftTop();
if (lt.x != 0 || lt.y != 0) {
ALOGE("Crop left top corner [%d, %d] not at origin", lt.x, lt.y);
- return AMEDIA_ERROR_UNKNOWN;
+ // return AMEDIA_ERROR_UNKNOWN;
}
```

チェックを外した後にエッジが残っている場合があります。 ローカルプレーヤーはソースの作物を制御します。WebViewはgetHardwareBufferを通してGericalBufferを得、appコードで作物を処理しなければなりません。 フレームワークは、現在修正できません。 性能コストを抑えるFBC アンドロイド11/earlier:ハードウェア/ロックチップ/omx_il:

```diff
diff --git a/osal/Rockchip_OSAL_Android.cpp b/osal/Rockchip_OSAL_Android.cpp
index 5950cd0..ac599cf 100755
--- a/osal/Rockchip_OSAL_Android.cpp
+++ b/osal/Rockchip_OSAL_Android.cpp
@@ -317,6 +317,7 @@ OMX_BOOL Rockchip_OSAL_Check_Use_FBCMode(OMX_VIDEO_CODINGTYPE
codecId, int32_t d
OMX_U32 pValue;
OMX_U32 width, height;
+ return OMX_FALSE;
if (pPort->bufferProcessType != BUFFER_SHARE) {
return OMX_FALSE;
}
```

アンドロイド12+:vendor/rockchip/hardware/interfaces/codec2:

```diff
diff --git a/component/osal/C2RKChipCapDef.cpp
b/component/osal/C2RKChipCapDef.cpp
index 78659ab..b66fb31 100644
--- a/component/osal/C2RKChipCapDef.cpp
+++ b/component/osal/C2RKChipCapDef.cpp
@@ -297,6 +297,7 @@ uint32_t C2RKChipCapDef::getGrallocVersion() {
uint32_t C2RKChipCapDef::getFbcOutputMode(MppCodingType codecId) {
uint32_t fbcMode = 0;
+ return 0;
for (int i = 0; i < mChipCapInfo->fbcCapNum; i++) {
if (mChipCapInfo->fbcCaps[i].codecId == codecId) {
```

### 3.3 iQiyi持久力プレイバッククラッシュ {#33-iqiyi-endurance-playback-crash}

Android10+ では、メディアプレイヤーのサーフェスレイト:BufferMode は SurfaceChange になり、新しいバッファと古いもののリリースが必要です。 非ゼロ参照は、古い DMA バッファを保持します。, 低いメートルとクラッシュを使用して. VPU 添付の DMA バッファの継続的増加数を確認します。 パッチ [423914](https://redmine.rock-chips.com/issues/423914)。

```sh
cat /d/dma_buf/bufinfo
```

### 3.4 ライブサムネイルの失敗 {#34-live-thumbnail-failure}

MediaMetadataRetrieverは再生中に失敗します。サムネイルは帯域幅を保存し、背景の作業がフォアグラウンド再生を妨げるためです。 Android12+ は、システムプロップファイルで使用できるプロパティを以下に公開します。 以前のバージョンでは、Redmineエンジニアリングチャネルを介して更新されたライブラリが必要です。

```text
MediaMetadataRetrieverJNI( 1574): getFrameAtTime: videoFrame is a NULL pointer
```

```sh
setprop rt_retriever_enable 1
```

### 3.5 RK356X緑色録画/RGAエラー {#35-rk356x-green-recordingrga-error}

```text
E/rga_mm ( 0): RGA_MMU unsupported Memory larger than 4G!
E/rga_mm ( 0): scheduler core[4] unsupported mm_flag[0x0]!
E/rga_mm ( 0): rga_mm_map_buffer map dma_buf error!
E/rga_mm ( 0): job buffer map failed!
E/rga_mm ( 0): src channel map job buffer failed!
E/rga_mm ( 0): failed to map buffer
```

RGA2はアドレス32bitだけ、従って緩衝は4Gの下でなければなりません。 RK356Xエンコーディングは、整列バッファーを必要とします。CodecはRGAプリプロセッシングを使用します。 src/dst 上4Gは失敗します。 グラローロックは最終的に割り当てます。

1. グラフィックスバッファアロケータとGRALLOC_USAGE_WITHIN_4Gでdstを割り当てます。
2. srcは、BufferQueueのプロデューサーであるSurfaceから来ています。Codecは消費者です。 消費者の使用法は生産者の配分に影響を与えます。 GRALLOC_USAGE_HW_VIDEO_ENCODERはハードウェアのエンコーディングを識別します。Grallocはこの使用時およびRK356Xの適用で下4Gを割り当てなければなりません。 [425094](https://redmine.rock-chips.com/issues/425094) を参照してください。

### 3.6 メディアのフォーマットを無効にする {#36-disable-media-formats}

MediaPlayer は、設定でフォーマットを除外できます。 目的の名前 RK3588 と VC1/VP9 および AAC/MP3 は無効にしましたが、パッチ ターゲット RK3566/RK3567/RK3568;実際の SDK を検証して下さい。 地方VP9の著作権は、法的決定として扱われません。 デバイス/ロックチップ/共通を変更します。

```diff
diff --git a/rt_video_config.xml b/rt_video_config.xml
index 067b81a8..46ec980b 100644
--- a/rt_video_config.xml
+++ b/rt_video_config.xml
@@ -224,6 +224,7 @@
<chip name="RK3566,RK3567,RK3568">
<include
name="mpeg1,mpeg2,mpeg4,vp8,h264_8k_10bit_high422,hevc_8k_10bit"/>
<include name="vp9_4k_10bit"/>
+ <forbid name="vc1,vp9"/>
</chip>
<chip name="RK3528">
diff --git a/rt_audio_config.xml b/rt_audio_config.xml
index 182e2a83..af645673 100644
--- a/rt_audio_config.xml
+++ b/rt_audio_config.xml
@@ -34,4 +34,10 @@
<formats>
</formats>
</bitstream>
+ <forbid>
+ <formats>
+ <format>AAC</format>
+ <format>MP3</format>
+ </formats>
+ </forbid>
</sound>
```

検証更新/system/etc/rt_audio_config.xmlとrt_video_config.xmlのため、再生を再起動します。 その他の選択可能な除外:

```text
Video: mpeg1, mpeg2, h263, mpeg4, wmv1, wmv2, wmv3, h264, vp8, vp9, hevc, vc1, avs, avs+, avs2, flv1, av1
Audio: AAC, APE, MP3, WMALOSSLESS, WMAPRO, WMAV1, WMAV2, ADPCM_IMA_QT, VORBIS, PCM_S16LE, PCM_S24LE, FLAC, MP1, MP2, AMR_WB, AMR_NB
```

### 3.7 Reddish Camera4K再生 {#37-reddish-camera4k-playback}

アンドロイドのデフォルトはcolorAspectが不在であるとき、解像度によってBT2020に、Androidのデフォルトでは、Androidのデフォルトでは、HDR対応デバイスがenableHDRになるため、カメラ/カメラRecorder4K録画は赤み/生存見えるかもしれません。 ソースは表示利益として鮮やかさを記述します。 不要な場合は、フレームワーク/av setDefaultCodecColorAspectsIfNeeded のデフォルト toBT709 を変更します。正確なしきい値はコードにあります:

```diff
diff --git a/media/libstagefright/foundation/ColorUtils.cpp
b/media/libstagefright/foundation/ColorUtils.cpp
index fa722b5572..f253b68780 100644
--- a/media/libstagefright/foundation/ColorUtils.cpp
+++ b/media/libstagefright/foundation/ColorUtils.cpp
@@ -377,8 +377,8 @@ void ColorUtils::setDefaultCodecColorAspectsIfNeeded(
// Default to BT2020, BT709 or BT601 based on size. Allow 2.35:1 aspect
ratio. Limit BT601
// to PAL or smaller, BT2020 to 4K or larger, leaving BT709 for all
resolutions in between.
if (width >= 3840 || height >= 3840 || width * (int64_t)height >= 3840 *
1634) {
- primaries = ColorAspects::PrimariesBT2020;
- coeffs = ColorAspects::MatrixBT2020;
+ primaries = ColorAspects::PrimariesBT709_5;
+ coeffs = ColorAspects::MatrixBT709_5;
} else if ((width <= 720 && height > 480 && height <= 576)
|| (height <= 720 && width > 480 && width <= 576)) {
primaries = ColorAspects::PrimariesBT601_6_625;
```

### 3.8 ビデオ間の黒いフレーム {#38-black-frame-between-videos}

デフォルトはフレームモードが前の最終フレームを次の最初のフレームまで保持します。 再生終了時に黒い表面フレームを注入するブラックフレームモード。 Android MediaPlayerアプリケーションは、このプロパティを有効にしたり、システムプロップファイルに含めることができます。

```sh
setprop media.rockit.video.black_frame 1
```

## 参考資料 {#references}

[ArmSoM のドキュメント](https://docs.armsom.org/) Redmineリンクは、ソースパッチ参照であり、認証されたログインを必要とする場合があります。パッチは取得されていないか、ハードウェア検証済みではありません。

{% endraw %}
