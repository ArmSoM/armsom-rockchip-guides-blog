---
title: После обрезки одного столбца камера Rockchip меняет цвет. Как проверить фазу Байера?
description: Восстановите цветовую решётку от первого оставшегося пикселя RAW до настройки ISP.
excerpt: Восстановите цветовую решётку от первого оставшегося пикселя RAW до настройки ISP.
translation_key: rockchip-isp-bayer-phase-crop-origin
slug: rockchip-isp-bayer-phase-crop-origin
lang: ru
date: '2026-12-08'
last_modified_at: '2026-12-10'
author: ArmSoM Editorial
category: camera
products: []
tags:
- Rockchip ISP
- Bayer
- RAW
image: /assets/engineering-notes-d-20261208/rockchip-isp-bayer-phase-crop-origin-en.webp
social_image: /assets/engineering-notes-d-20261208/rockchip-isp-bayer-phase-crop-origin-en.webp
social_image_alt: Сдвиг RGGB на пиксель вправо или вниз даёт разные решётки Байера.
---

## Найдите место обрезки

При одинаковых освещении и экспозиции снимите два небольших кадра RAW. Сдвиньте начало второго на один столбец. Уточните, что обрезка выполняется до демозаики. Обрезка уже готового RGB или YUV не меняет решётку, которую видел демозаик.

## Выпишите четыре пикселя

Пусть две первые строки исходника начинаются с RG и GB. После удаления первого столбца они начинаются с GR и BG: получается GRBG. Удаление только первой строки даёт GBRG, сдвиг на один по обеим осям — BGGR. Равный размер кадров не гарантирует одинаковую фазу.

![Сдвиг RGGB на пиксель вправо или вниз даёт разные решётки Байера.](/assets/engineering-notes-d-20261208/rockchip-isp-bayer-phase-crop-origin-en.webp)

*Сдвиг RGGB на пиксель вправо или вниз даёт разные решётки Байера.*

```bash
media-ctl -p
v4l2-ctl -d /dev/v4l-subdev0 --get-subdev-fmt pad=0
v4l2-ctl -d /dev/v4l-subdev0 --get-subdev-selection pad=0,target=crop
```

## Сверьтесь с устройством

Запишите отзеркаливание, переворот, код media-bus, принятый прямоугольник и выходной формат. Драйвер может выровнять начало на чётную координату или обновить код сам. Используйте фактически прочитанные координаты. Если фаза согласована, проверьте отдельно баланс белого и цветовую матрицу.

Для контроля обрежьте тот же RGGB с начала (2,2). Если выполняется лишь обрезка без переворота и масштабирования, чётные координаты сохраняют исходную фазу. Сравните с (1,0).

**Как проверить влияние обрезки на одном сохранённом кадре RGGB?**

Вырежьте четыре одинаковых окна с началом в (0,0), (1,0), (0,1) и (1,1). Остальную обработку оставьте одинаковой. Если первая координата — x, первые блоки 2×2 должны иметь порядок RGGB, GRBG, GBRG и BGGR соответственно.

## Источники и дополнительные материалы

- [Linux V4L2 · Bayer RAW formats](https://docs.kernel.org/userspace-api/media/v4l/pixfmt-srggb8.html)
- [Linux V4L2 · Sub-device interface](https://docs.kernel.org/userspace-api/media/v4l/dev-subdev.html)
- [Rockchip RKIPC: потоки продуктов, разработка, полный API и параметры ini](/ru/articles/173-rockchip-linux-rkipc/)
