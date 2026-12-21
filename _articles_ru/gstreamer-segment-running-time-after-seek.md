---
title: 'GStreamer после перемотки: почему PTS 12 секунд соответствует третьей секунде работы?'
description: Переведите метку буфера через его GstSegment, прежде чем искать опоздание воспроизведения.
excerpt: Переведите метку буфера через его GstSegment, прежде чем искать опоздание воспроизведения.
translation_key: gstreamer-segment-running-time-after-seek
slug: gstreamer-segment-running-time-after-seek
lang: ru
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
social_image_alt: На обеих шкалах кадр расположен на 240 мс правее начала сегмента.
---

## Откуда взялась метка

На одном выходе декодера или входе приёмника запишите событие SEGMENT и PTS следующих буферов. PTS задаёт время показа. Разность часов конвейера и base_time даёт время работы по часам конвейера. Позиция перемотки на экране имеет другую точку отсчёта.

## Расчёт для прямого хода

Пусть формат TIME, rate=1, offset=0, начало сегмента 12,000 с, а base равна 3,000 с. Буфер с PTS 12,240 с находится на 0,240 с дальше начала сегмента. Его время работы равно 3,240 с. После перемотки PTS вполне может сохранять координату на шкале файла.

![На обеих шкалах кадр расположен на 240 мс правее начала сегмента.](/assets/engineering-notes-d-20261208/gstreamer-segment-running-time-after-seek-en.webp)

*На обеих шкалах кадр расположен на 240 мс правее начала сегмента.*

```c
GstClockTime pts = GST_BUFFER_PTS (buffer);
if (GST_CLOCK_TIME_IS_VALID (pts)) {
    GstClockTime rt = gst_segment_to_running_time (segment, GST_FORMAT_TIME, pts);
    if (GST_CLOCK_TIME_IS_VALID (rt))
        g_print ("running time: %" GST_TIME_FORMAT "\n", GST_TIME_ARGS (rt));
}
```

## Проверка в приложении

Вызовите gst_segment_to_running_time для текущего сегмента и проверьте результат. Отмечайте отсутствующие метки, позиции вне сегмента и выборки, разделённые новой перемоткой. При рывках сравните пересчитанные значения с часами конвейера с учётом задержки приёмника. Сохраните записи до и после перемотки.

Три секунды взяты из base конкретного сегмента. Другая перемотка, особенно с flush, может сбросить время выполнения. При каждом SEGMENT читайте фактическое значение.

**Можно ли сравнить PTS 10 секунд до и после перемотки?**

Пронумеруйте события SEGMENT и сопоставьте каждый буфер с сегментом, действовавшим при его получении. Вычислите running time отдельно в каждом сегменте. По журналу, где остались только два значения PTS, длительность остановки определить нельзя.

## Источники и дополнительные материалы

- [GStreamer · Synchronisation](https://gstreamer.freedesktop.org/documentation/additional/design/synchronisation.html)
- [GStreamer · GstSegment](https://gstreamer.freedesktop.org/documentation/gstreamer/gstsegment.html)
- [Где NV12 превращается в RGB в конвейере GStreamer на Rockchip?](/ru/articles/gstreamer-rockchip-negotiated-caps/)
