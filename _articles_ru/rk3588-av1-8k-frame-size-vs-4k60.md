---
title: Декодирует ли RK3588 видео AV1 в 8K? Как читать строку 4K60
description: Для проигрывателя на Sige7 или AIM7 разделяйте размер кадра AV1 и частоту. В таблице Rockchip V1.5.0 для AV1 указано 3840×2160 при 60 кадрах/с.
excerpt: Для проигрывателя на Sige7 или AIM7 разделяйте размер кадра AV1 и частоту. В таблице Rockchip V1.5.0 для AV1 указано 3840×2160 при 60 кадрах/с.
translation_key: rk3588-av1-8k-frame-size-vs-4k60
slug: rk3588-av1-8k-frame-size-vs-4k60
lang: ru
date: '2026-12-18'
author: ArmSoM Editorial
category: media
products:
- Sige7
- AIM7
tags:
- RK3588
- AV1
- HEVC
image: /assets/fae-engineering-20261218/rk3588-av1-8k-frame-size-vs-4k60-en.webp
social_image: /assets/fae-engineering-20261218/rk3588-av1-8k-frame-size-vs-4k60-en.webp
social_image_alt: Размер AV1 и частоты декодирования AV1 и HEVC описывают разные ограничения.
---

## Уточните кодек и направление

Предельный размер AV1 достигает 7680×4320. Для декодирования H.265 указано 60 кадров/с при 7680×4320, для кодирования H.265 при том же размере указано 30. В кадре 8K вчетверо больше пикселей, но простое деление не предскажет скорость AV1.

## Изучите файл

Команда `ffprobe` покажет кодек первого видеопотока, профиль, размер, формат пикселей и среднюю частоту. Значение `avg_frame_rate` 60/1 характеризует файл. Частоту декодирования измеряют отдельно. Если битрейт отсутствует, пометьте его как неизвестный.

```bash
ffprobe -v error -select_streams v:0 \
  -show_entries stream=codec_name,profile,width,height,pix_fmt,avg_frame_rate,bit_rate \
  -of default=noprint_wrappers=1 sample.mkv
```

![Размер AV1 и частоты декодирования AV1 и HEVC описывают разные ограничения.](/assets/fae-engineering-20261218/rk3588-av1-8k-frame-size-vs-4k60-en.webp)

*Размер AV1 и частоты декодирования AV1 и HEVC описывают разные ограничения.*

## Повторите тест с выводом

Проверьте по журналу аппаратный декодер. После прогрева подсчитайте кадры за 60 секунд на локальном ролике. Повторите с масштабированием, композицией и экраном. Запишите пропуски и режим дисплея. Если задержка появилась на втором этапе, проверьте копирование, время отрисовки и частоту обновления.

При 60 кадрах/с за минуту ожидается около 3600 кадров. Если декодировано 3600, а показано 3420 разных кадров, разница составляет 5%. Окна измерения совпадают, намеренного пропуска нет.

**Поможет смена контейнера на MP4?**

Кодек сохранится. Исключите проблемы разделения потоков и временных меток. Для 8K60 проверьте весь тракт на целевом материале.

## Документация и другие материалы

- Rockchip · RK3588 Multimedia Codec Benchmark V1.5.0 · RK-FB-SF-015 · с. 8–9, 11
- [ArmSoM Sige7](https://www.armsom.org/sige7) · [Sige7 Документация платы](https://docs.armsom.org/armsom-sige7)
- [ArmSoM AIM7](https://www.armsom.org/aim7) · [AIM7 Документация платы](https://docs.armsom.org/armsom-aim7)
- [Аппаратные video-конвейеры в Rockchip Linux](/ru/articles/008-rockchip-hardware-video-pipelines/)
- [FFmpeg · ffprobe](https://ffmpeg.org/ffprobe.html)
