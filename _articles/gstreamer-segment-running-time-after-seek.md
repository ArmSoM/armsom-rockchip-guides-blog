---
title: 'GStreamer after a seek: how can a 12-second PTS play at running time 3 seconds?'
description: Translate buffer timestamps with their GstSegment before diagnosing lateness in a Rockchip playback pipeline.
excerpt: Translate buffer timestamps with their GstSegment before diagnosing lateness in a Rockchip playback pipeline.
translation_key: gstreamer-segment-running-time-after-seek
slug: gstreamer-segment-running-time-after-seek
lang: en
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
social_image_alt: The same frame is 240 ms past the segment origin on both axes.
---

## Identify the two clocks

At a single decoder output or sink pad, record the SEGMENT event and the PTS of subsequent buffers. PTS is a presentation timestamp. The pipeline clock minus base_time is clock running time. Subtracting the displayed seek position from either value mixes different origins.

## Work through a forward segment

Suppose the format is TIME, rate is 1, offset is zero, start is 12.000 s and base is 3.000 s. A buffer at PTS 12.240 s is 0.240 s into this segment. Its running time is 3.240 s. The first timestamps after a seek can legitimately retain their position on the media timeline.

![The same frame is 240 ms past the segment origin on both axes.](/assets/engineering-notes-d-20261208/gstreamer-segment-running-time-after-seek-en.webp)

*The same frame is 240 ms past the segment origin on both axes.*

```c
GstClockTime pts = GST_BUFFER_PTS (buffer);
if (GST_CLOCK_TIME_IS_VALID (pts)) {
    GstClockTime rt = gst_segment_to_running_time (segment, GST_FORMAT_TIME, pts);
    if (GST_CLOCK_TIME_IS_VALID (rt))
        g_print ("running time: %" GST_TIME_FORMAT "\n", GST_TIME_ARGS (rt));
}
```

## Use the segment the buffer belongs to

Call gst_segment_to_running_time on the current segment and check the result. Flag absent timestamps, out-of-segment positions and samples separated by another seek. To investigate stutter, compare converted times against the pipeline clock while accounting for sink latency. Save logs from both sides of the seek.

The three seconds come from the base of this particular segment. Another seek, particularly a flushing seek, may reset running time. Read the new segment each time rather than hard-coding the offset from an earlier trace.

**Can two buffers with a PTS of 10 seconds be compared across a seek?**

Number the two SEGMENT events and associate each buffer with the segment active when it arrived. Convert each timestamp to running time in its own segment. A trace containing only the two PTS values lacks enough information to measure a playback stall.

## Sources and related reading

- [GStreamer · Synchronisation](https://gstreamer.freedesktop.org/documentation/additional/design/synchronisation.html)
- [GStreamer · GstSegment](https://gstreamer.freedesktop.org/documentation/gstreamer/gstsegment.html)
- [Where does NV12 become RGB in a Rockchip GStreamer pipeline?](/articles/gstreamer-rockchip-negotiated-caps/)
