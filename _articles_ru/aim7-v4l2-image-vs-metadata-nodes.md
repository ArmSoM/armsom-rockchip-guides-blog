---
title: Камеры ArmSoM AIM7. Какой узел /dev/video передаёт изображение?
description: В тракте захвата и обработки RK3588 один сенсор может создавать несколько узлов V4L2. Определите тип данных каждого узла, а затем сопоставьте его с объективом.
excerpt: В тракте захвата и обработки RK3588 один сенсор может создавать несколько узлов V4L2. Определите тип данных каждого узла, а затем сопоставьте его с объективом.
translation_key: aim7-v4l2-image-vs-metadata-nodes
slug: aim7-v4l2-image-vs-metadata-nodes
lang: ru
date: '2026-12-14'
author: ArmSoM Editorial
category: camera
products:
- AIM7
tags:
- AIM7
- RK3588
- V4L2
image: /assets/engineering-notes-e-20261214/aim7-v4l2-image-vs-metadata-nodes-en.webp
social_image: /assets/engineering-notes-e-20261214/aim7-v4l2-image-vs-metadata-nodes-en.webp
social_image_alt: В этом примере один узел выдаёт пиксели, другой — метаданные. Номера могут меняться.
---

## Проследите активный маршрут

Установив `v4l-utils` на AIM7, выведите узлы по устройствам. Вместо `/dev/media0` укажите медиаустройство камеры. Пройдите по активным связям от сенсора через приёмник и ISP до выходов. Если задействованы два устройства, изучите оба графа.

## Проверьте возможности узла

Если поле Capabilities в `VIDIOC_QUERYCAP` содержит флаг Device Capabilities, читайте Device Caps. Изображения передают Video Capture и Video Capture Multiplanar. Узел только с Metadata Capture выдаёт, например, статистику. Video Output принимает данные от приложения.

![В этом примере один узел выдаёт пиксели, другой — метаданные. Номера могут меняться.](/assets/engineering-notes-e-20261214/aim7-v4l2-image-vs-metadata-nodes-en.webp)

*В этом примере один узел выдаёт пиксели, другой — метаданные. Номера могут меняться.*

## Сопоставьте разъём с кадром

Замените `video2` нужным узлом и найдите форматы пикселей, например NV12. Откройте потоки совместимой программой и переместите карточку с номером перед одним объективом. Запишите сенсор, имя сущности, узел и формат изменившегося потока.

```bash
v4l2-ctl --list-devices
media-ctl -d /dev/media0 -p
v4l2-ctl -d /dev/video2 -D
v4l2-ctl -d /dev/video2 --list-formats-ext
```

Если NV12 доступен в нескольких узлах, сравните разрешения и изображения. Один ISP может выдавать полный и уменьшенный кадры. Если принять их за разные камеры, оценка пропускной способности и частоты кадров будет неверной.

**После перезагрузки номер другой?**

Повторите поиск по сущности и связям. Если карточка видна на двух выходах, проверьте, не принадлежат ли они одному сенсору.

## Документация и другие материалы

- [ArmSoM AIM7 · Страница продукта](https://www.armsom.org/aim7) · [Документация платы](https://docs.armsom.org/armsom-aim7)
- [Четыре камеры на ArmSoM AIM7: прототип машинного зрения на RK3588](/ru/articles/armsom-aim7-four-camera-preview/)
- [V4L2 · VIDIOC_QUERYCAP](https://docs.kernel.org/userspace-api/media/v4l/vidioc-querycap.html)
- [V4L2 · Metadata](https://docs.kernel.org/userspace-api/media/v4l/dev-meta.html)
