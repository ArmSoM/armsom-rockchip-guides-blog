---
title: 'DRM/KMS double buffering: when is the old framebuffer safe to redraw?'
description: For one CRTC, one plane and two distinct backing buffers, track ownership through the page-flip completion event.
excerpt: For one CRTC, one plane and two distinct backing buffers, track ownership through the page-flip completion event.
translation_key: linux-drm-page-flip-buffer-reuse
slug: linux-drm-page-flip-buffer-reuse
lang: en
date: '2026-12-08'
last_modified_at: '2026-12-10'
author: ArmSoM Editorial
category: media
products: []
tags:
- DRM
- KMS
- page flip
image: /assets/engineering-notes-d-20261208/linux-drm-page-flip-buffer-reuse-en.webp
social_image: /assets/engineering-notes-d-20261208/linux-drm-page-flip-buffer-reuse-en.webp
social_image_alt: A normal page flip switches scanout from A to B; reuse A after the matching event.
---

## Name both buffers

Suppose A is being scanned out and drawing into B has finished. Queue a normal vblank-synchronised flip to B with DRM_MODE_PAGE_FLIP_EVENT. A successful return means the request was accepted. Editing A now may modify visible pixels; editing B may corrupt the frame about to appear.

## Hand ownership back on completion

Tag the request with a frame number and handle the completion event for that request and CRTC. B has taken over scanout in this example, freeing A for drawing. The example assumes separate backing storage. Other CRTCs, planes or processing devices can extend A's lifetime independently.

![A normal page flip switches scanout from A to B; reuse A after the matching event.](/assets/engineering-notes-d-20261208/linux-drm-page-flip-buffer-reuse-en.webp)

*A normal page flip switches scanout from A to B; reuse A after the matching event.*

```text
t0     scanout(A)     render(B) complete
t1     flip(B, event requested) -> accepted
t2     flip-complete(B, same CRTC)
t3     render(A)
```

## Diagnose an occasional tear

Log request number, buffer IDs, submission result, event receipt and the next write to A. If the write precedes completion, fix the ownership handoff. A 60 Hz refresh lasts about 16.67 ms, but the process can miss a refresh. A fixed sleep cannot establish that a particular flip completed.

If submission fails, keep A marked as displayed, log the error and continue tracking requests actually queued. Advancing the buffer index on failure can surface as visual corruption one frame later.

**Two page-flip requests have interleaved logs. Which one completed?**

Record a request ID, CRTC, old buffer and new buffer at submission, then carry that ID into the callback. If the trace only says “flip done”, add the missing association before using that event to hand a buffer back to the renderer.

## Sources and related reading

- [Linux · KMS page flipping](https://docs.kernel.org/gpu/drm-kms.html)
- [Linux · DRM userspace API](https://docs.kernel.org/gpu/drm-uapi.html)
- [DRM KMS Multi Display Bring Up on Rockchip RK3588 and RK3576](/articles/007-drm-kms-multi-display/)
