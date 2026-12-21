---
title: RK3576 воспроизводит H.264, но не кодирует заново с MBAFF
description: Для архива на Sige5 или CM5 уточните, нужен ли исходный поток или только корректное изображение. От этого зависит путь обработки.
excerpt: Для архива на Sige5 или CM5 уточните, нужен ли исходный поток или только корректное изображение. От этого зависит путь обработки.
translation_key: rk3576-h264-mbaff-transcoding
slug: rk3576-h264-mbaff-transcoding
lang: ru
date: '2026-12-15'
author: ArmSoM Editorial
category: media
products:
- CM5
- Sige5
tags:
- RK3576
- H.264
- MBAFF
image: /assets/fae-engineering-20261215/rk3576-h264-mbaff-transcoding-en.webp
social_image: /assets/fae-engineering-20261215/rk3576-h264-mbaff-transcoding-en.webp
social_image_alt: Декодирование, копирование потока и повторное кодирование предъявляют разные требования.
---

## Сравните декодер и кодер

В таблице RK3576 декодер H.264 поддерживает MBAFF, а кодер исключает этот режим. MBAFF позволяет выбирать кадровое или полевое кодирование для пар макроблоков. Воспроизведение подтверждает только возможность чтения.

## Изучите заголовки последовательности

Команды проверяют первый видеопоток. `ffprobe` показывает в том числе порядок полей. В сборке FFmpeg с `trace_headers` вторая команда выводит флаги SPS. Если `frame_mbs_only_flag` равен 1, второго флага нет. Значения 0 и 1 соответственно разрешают MBAFF. Фактическое использование уточняйте по данным отдельных изображений.

```bash
ffprobe -v error -select_streams v:0 \
  -show_entries stream=codec_name,profile,field_order,avg_frame_rate,pix_fmt \
  -of default=noprint_wrappers=1 sample.mp4

ffmpeg -hide_banner -loglevel info -i sample.mp4 -map 0:v:0 \
  -c:v copy -bsf:v trace_headers -frames:v 60 -f null - 2>&1 |
  grep -E 'frame_mbs_only_flag|mb_adaptive_frame_field_flag'
```

![Декодирование, копирование потока и повторное кодирование предъявляют разные требования.](/assets/fae-engineering-20261215/rk3576-h264-mbaff-transcoding-en.webp)

*Декодирование, копирование потока и повторное кодирование предъявляют разные требования.*

## Согласуйте способ передачи

При смене контейнера попробуйте копирование потока, если формат его принимает. Для масштабирования и надписей рассмотрите устранение чересстрочности с прогрессивным выходом. На горизонтальной панораме проверьте гребёнку, плавность, частоту кадров и синхронизацию звука.

Команда берёт заголовки начала потока. При пустом результате уберите последний grep, проверьте наличие фильтра и формат H.264.

**Нужно заново кодировать именно в MBAFF?**

Подберите кодер с явной поддержкой и проверьте заголовки результата. Уточните это до выбора аппаратного решения.

## Документация и другие материалы

- Rockchip · RK3576 Multimedia Codec Benchmark V1.2.0 · RK-FB-SF-016 · с. 7, 9
- [ArmSoM CM5](https://www.armsom.org/cm5) · [CM5 Документация платы](https://docs.armsom.org/armsom-cm5)
- [ArmSoM Sige5](https://www.armsom.org/sige5) · [Sige5 Документация платы](https://docs.armsom.org/armsom-sige5)
- [Аппаратные video-конвейеры в Rockchip Linux](/ru/articles/008-rockchip-hardware-video-pipelines/)
- [FFmpeg · ffprobe](https://ffmpeg.org/ffprobe.html)
- [FFmpeg · trace_headers](https://ffmpeg.org/ffmpeg-bitstream-filters.html#trace_005fheaders)
