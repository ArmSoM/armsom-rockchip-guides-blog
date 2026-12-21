---
title: Где NV12 превращается в RGB в конвейере GStreamer на Rockchip?
description: Проверяем согласованные caps на контактах конвейера с одним тестовым кадром.
excerpt: Проверяем согласованные caps на контактах конвейера с одним тестовым кадром.
translation_key: gstreamer-rockchip-negotiated-caps
slug: gstreamer-rockchip-negotiated-caps
lang: ru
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
social_image_alt: Согласованный NV12 на входе преобразователя и RGB на выходе
---

Список форматов плагина описывает возможности. При ошибке цвета нужно узнать, какой формат действительно согласовала каждая пара соседних контактов.

## Соберите контрольный пример

Команда ниже создаёт один тестовый кадр без камеры и плагинов Rockchip. Первый фильтр требует NV12, второй — RGB. Пиксели преобразует videoconvert. Имя элемента identity помогает найти нужное место в выводе.

```bash
gst-inspect-1.0 videoconvert
gst-launch-1.0 -v videotestsrc num-buffers=1 \
  ! 'video/x-raw,format=NV12' ! identity name=probe \
  ! videoconvert ! 'video/x-raw,format=RGB' ! fakesink
```

![Согласованный NV12 на входе преобразователя и RGB на выходе](/assets/engineering-notes-20261208/gstreamer-rockchip-negotiated-caps.webp)

## Сравните вход и выход

В подробном выводе найдите выход probe, вход и выход преобразователя. На входе ожидается NV12, на выходе RGB. Удаление преобразователя оставляет несовместимые требования к формату. Сам capsfilter лишь ограничивает допустимые варианты.

Найдите последнее успешное согласование. Если probe сообщает NV12, а следующий элемент отвергает соединение, сохраните caps обоих контактов и проверьте формат и память на стороне приёмника.

## Проверьте цепочку MPP

Запишите установленный декодер, формат, размер кадра, частоту и требования к памяти на каждом соединении. Совпадения NV12 бывает мало при разных типах памяти. По одному формату нельзя установить отсутствие копирования.

## Технические источники и материалы

- [GStreamer · Capsfilter](https://gstreamer.freedesktop.org/documentation/coreelements/capsfilter.html)
- [GStreamer · Pads and capabilities](https://gstreamer.freedesktop.org/documentation/application-development/basics/pads.html)
- [Руководство пользователя Rockchip Linux GStreamer](/ru/articles/195-rockchip-linux-gstreamer/)
