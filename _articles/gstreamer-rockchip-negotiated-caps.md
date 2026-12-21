---
title: Where does NV12 become RGB in a Rockchip GStreamer pipeline?
description: Trace negotiated pad caps with a one-frame test before changing a hardware video pipeline.
excerpt: Trace negotiated pad caps with a one-frame test before changing a hardware video pipeline.
translation_key: gstreamer-rockchip-negotiated-caps
slug: gstreamer-rockchip-negotiated-caps
lang: en
date: '2026-12-08'
author: ArmSoM Editorial
category: linux
products: []
tags:
- GStreamer
- NV12
- MPP
image: /assets/engineering-notes-20261208/gstreamer-rockchip-negotiated-caps.webp
social_image: /assets/engineering-notes-20261208/gstreamer-rockchip-negotiated-caps-share.webp
social_image_alt: Negotiated NV12 at the converter input and RGB at its output
---

A plugin can advertise several formats. A color problem depends on which format each pair of pads actually selected in the running pipeline.

## Build a one-frame control

The command below uses a test pattern and needs no camera or Rockchip plugin. The first filter requires NV12, the second RGB. The videoconvert element performs the conversion. The identity element gives the log an easy-to-find probe name.

```bash
gst-inspect-1.0 videoconvert
gst-launch-1.0 -v videotestsrc num-buffers=1 \
  ! 'video/x-raw,format=NV12' ! identity name=probe \
  ! videoconvert ! 'video/x-raw,format=RGB' ! fakesink
```

![Negotiated NV12 at the converter input and RGB at its output](/assets/engineering-notes-20261208/gstreamer-rockchip-negotiated-caps.webp)

## Read both sides of the converter

Find the probe source pad and the converter sink and source pads in verbose output. Expect NV12 at the converter input and RGB at its output. Remove the converter and the two incompatible requirements will prevent linking or negotiation. A capsfilter enforces constraints without converting pixels.

Locate the last successful negotiation before making changes. If probe reports NV12 but the next element rejects the link, save both pad caps and inspect the downstream format and memory requirements first.

## Transfer the method to MPP

Record the installed decoder and the negotiated format, dimensions, frame rate and memory features at each link. Two NV12 pads can still disagree on memory type. A pixel-format match alone cannot establish that a transfer is zero-copy.

## Technical references and further reading

- [GStreamer · Capsfilter](https://gstreamer.freedesktop.org/documentation/coreelements/capsfilter.html)
- [GStreamer · Pads and capabilities](https://gstreamer.freedesktop.org/documentation/application-development/basics/pads.html)
- [Rockchip Linux GStreamer User Guide](/articles/195-rockchip-linux-gstreamer/)
