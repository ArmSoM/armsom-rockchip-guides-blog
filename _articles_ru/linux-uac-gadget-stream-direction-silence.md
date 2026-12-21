---
title: USB-аудиоустройство видно, но звука нет. Направления UAC IN и OUT
description: Почему воспроизведение на Linux-хосте Sige5 запускает запись на USB-устройстве? Оба направления задаются относительно хоста.
excerpt: Почему воспроизведение на Linux-хосте Sige5 запускает запись на USB-устройстве? Оба направления задаются относительно хоста.
translation_key: linux-uac-gadget-stream-direction-silence
slug: linux-uac-gadget-stream-direction-silence
lang: ru
date: '2026-12-18'
author: ArmSoM Editorial
category: media
products:
- Sige5
tags:
- USB Audio
- UAC
- ALSA
image: /assets/fae-engineering-20261218/linux-uac-gadget-stream-direction-silence-en.webp
social_image: /assets/fae-engineering-20261218/linux-uac-gadget-stream-direction-silence-en.webp
social_image_alt: Хост задаёт направление UAC. При воспроизведении устройство принимает данные.
---

## Проследите путь отсчётов

При воспроизведении хост передаёт данные через OUT. Устройство читает их и направляет на местный выход. При записи хост получает через IN сигнал микрофона устройства. В примере Rockchip для RV1126/RV1109 с Linux 4.19 первый путь называется `UAC_STREAM_RECORD`. В других BSP названия могут отличаться.

## Проверьте направления отдельно

Выведите списки воспроизведения и записи на хосте. Подставьте номера карты и устройства для каждого направления. На малой громкости проиграйте стереофайл 48 кГц, затем запишите пять секунд в новый файл. Пример рассчитан на стереозапись. Согласуйте параметры с устройством.

```bash
aplay -l
arecord -l
aplay -D hw:1,0 probe-48k-stereo.wav
arecord -D hw:1,0 -f S16_LE -r 48000 -c 2 -d 5 -t wav uac-test.wav
```

![Хост задаёт направление UAC. При воспроизведении устройство принимает данные.](/assets/fae-engineering-20261218/linux-uac-gadget-stream-direction-silence-en.webp)

*Хост задаёт направление UAC. При воспроизведении устройство принимает данные.*

## Сопоставьте события и данные

Сверьте `STREAM_DIRECTION` и `STREAM_STATE` с частотой, числом каналов и разрядностью. Если OUT активен, проверьте ненулевые отсчёты на входе USB и маршрут к динамику. При тишине в IN прослушайте микрофон до передачи на USB.

За пять секунд при 48 кГц, двух каналах и 16 битах получается 960 000 байт PCM плюс заголовок WAV. Даже файл правильного размера может содержать нули. Проверьте уровень и прослушайте запись.

**Определение устройства гарантирует оба направления?**

У микрофона может отсутствовать выход воспроизведения. Сверьте оба списка.

## Документация и другие материалы

- Rockchip · Linux UAC App V1.1.0 · RK-KF-YF-527 · с. 4–9, 17, 20–21
- [ArmSoM Sige5](https://www.armsom.org/sige5) · [Sige5 Документация платы](https://docs.armsom.org/armsom-sige5)
- [Rockchip USB Gadget UAC: настройка аудио, испытания и дескрипторы](/ru/articles/163-rockchip-usb-gadget-uac/)
- [ALSA · aplay / arecord](https://manpages.debian.org/bookworm/alsa-utils/aplay.1.en.html)
