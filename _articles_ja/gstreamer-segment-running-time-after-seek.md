---
title: GStreamer のシーク後、PTS が 12 秒のフレームを実行時間 3 秒で再生できる理由
description: Rockchip の再生パイプラインで遅延を疑う前に、GstSegment を使ってバッファーの時刻の基準をそろえます。
excerpt: Rockchip の再生パイプラインで遅延を疑う前に、GstSegment を使ってバッファーの時刻の基準をそろえます。
translation_key: gstreamer-segment-running-time-after-seek
slug: gstreamer-segment-running-time-after-seek
lang: ja
date: '2026-12-08'
last_modified_at: '2026-12-10'
author: ArmSoM Editorial
category: media
products: []
tags:
- GStreamer
- PTS
- GstSegment
image: /assets/engineering-notes-d-20261208/gstreamer-segment-running-time-after-seek-en.webp
social_image: /assets/engineering-notes-d-20261208/gstreamer-segment-running-time-after-seek-en.webp
social_image_alt: 同一フレームはどちらの時間軸でもセグメント先頭から 240 ms の位置にあります。
---

## 同じパッドで記録する

デコーダー出力またはシンクの一つのパッドで、SEGMENT イベントと、その後のバッファーの PTS を記録します。PTS は提示時刻です。パイプラインのクロックから base_time を引いた値はクロック側の実行時間です。画面の再生位置をそのまま差し引くと起点がそろいません。

## 順方向の例を計算する

形式を TIME、rate=1、offset=0 とし、start が 12.000 秒、base が 3.000 秒とします。PTS が 12.240 秒のバッファーはセグメント先頭から 0.240 秒進んでおり、実行時間は 3.240 秒です。シーク後の PTS に元のメディア上の時刻が現れても矛盾しません。

![同一フレームはどちらの時間軸でもセグメント先頭から 240 ms の位置にあります。](/assets/engineering-notes-d-20261208/gstreamer-segment-running-time-after-seek-en.webp)

*同一フレームはどちらの時間軸でもセグメント先頭から 240 ms の位置にあります。*

```c
GstClockTime pts = GST_BUFFER_PTS (buffer);
if (GST_CLOCK_TIME_IS_VALID (pts)) {
    GstClockTime rt = gst_segment_to_running_time (segment, GST_FORMAT_TIME, pts);
    if (GST_CLOCK_TIME_IS_VALID (rt))
        g_print ("running time: %" GST_TIME_FORMAT "\n", GST_TIME_ARGS (rt));
}
```

## 実際の再生で確認する

現在のセグメントを使って gst_segment_to_running_time を呼び、戻り値を確認します。PTS がない場合、セグメント外の場合、途中で再度シークした場合は区別します。コマ落ちを調べる際はシンクの遅延設定も考慮し、シーク前後の記録を保存します。

3 秒はこのセグメントの base です。フラッシュを伴うシークなどでは実行時間がリセットされる場合があります。シークのたびに新しいセグメントの値を読みます。

**シークの前後で PTS がともに 10 秒なら、そのまま比較できる？**

二つの SEGMENT イベントに番号を付け、各バッファを到着時に有効だったセグメントに対応付けます。それぞれのセグメントで running time に変換します。PTS しか残していないログからは、再生が何秒止まったかを求められません。

## 技術資料と関連記事

- [GStreamer · Synchronisation](https://gstreamer.freedesktop.org/documentation/additional/design/synchronisation.html)
- [GStreamer · GstSegment](https://gstreamer.freedesktop.org/documentation/gstreamer/gstsegment.html)
- [Rockchip の GStreamer で NV12 はどこで RGB に変わるか](/ja/articles/gstreamer-rockchip-negotiated-caps/)
