---
title: 'Orange Pi reports llvmpipe: finding out where OpenGL actually runs'
description: '"Desktop active" and "application using GPU" are two different things.'
excerpt: '"Desktop active" and "application using GPU" are two different things. Mesa''s llvmpipe is a software rasterizer. If the target application originally requires a GPU, you must first confirm which session and graphics API the read renderer belongs to. The SSH forwarding window and the local desktop may take different paths.'
translation_key: orange-pi-desktop-llvmpipe-diagnosis
slug: orange-pi-desktop-llvmpipe-diagnosis
lang: en
date: '2026-12-03'
author: ArmSoM
category: media
products:
- Sige5
tags:
- Orange Pi
- Sige5
- RK3576
image: /assets/rk3576/sige5.webp
---

Mesa's llvmpipe is a software rasterizer. If the target application originally requires a GPU, you must first confirm which session and graphics API the read renderer belongs to. The SSH forwarding window and the local desktop may take different paths.

## Collected in the real environment of the application

Document whether the application uses OpenGL, OpenGL ES, or Vulkan, and whether it runs on X11, Wayland, or direct display. Check the vendor and renderer reported by the corresponding tool in the same session. Executing glxinfo only from a remote terminal may detect a different context than the live application.

## Check kernel and user space

Check whether the GPU driver is successfully loaded, whether the application user can use the corresponding rendering node, and check the graphics library supporting the image. The container must also check whether the node and library are passed in. First verify with a small graphical example of the release version, and then return to the full business rendering.

## Acceptance with real pictures

Select the slowest frame or animation in the application and record the frame time and CPU usage. After switching the rendering path, you still need to compare the color and correctness. For Orange Pi and Sige5, the board type and image are recorded separately, and the results of the two sets of graphics stacks cannot be put together.

## View the renderer in an actual desktop session

~~~sh
glxinfo -B
~~~

This command is for the GLX context; Wayland native EGL or Vulkan should be based on the diagnosis of the corresponding API.

## Board documentation and references

![ArmSoM Sige5](/assets/rk3576/sige5.webp)

- [ArmSoM Sige5 · hardware and interface manual](https://docs.armsom.org/armsom-sige5) · [Sige5 · product page](https://www.armsom.org/sige5)
- [Mesa llvmpipe driver document](https://docs.mesa3d.org/drivers/llvmpipe.html)
- [Orange Pi official system build warehouse](https://github.com/orangepi-xunlong/orangepi-build)

## Related questions

- [A Raspberry Pi Chromium kiosk starts black on Sige5: where to look first](/articles/pi-kiosk-wayland-startup/)
- [One 4K video plays on Orange Pi and another stutters: compare the bitstreams](/articles/orange-pi-4k-codec-profile-limit/)
