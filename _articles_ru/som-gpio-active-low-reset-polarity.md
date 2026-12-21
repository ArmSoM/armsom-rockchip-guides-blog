---
title: GPIO показывает единицу, а устройство остаётся в сбросе. Это нормально?
description: Сопоставьте логическое значение Linux с точкой RESET_N на плате-носителе.
excerpt: Сопоставьте логическое значение Linux с точкой RESET_N на плате-носителе.
translation_key: som-gpio-active-low-reset-polarity
slug: som-gpio-active-low-reset-polarity
lang: ru
date: '2026-12-08'
author: ArmSoM Editorial
category: interfaces
products: []
tags:
- GPIO
- SoM
- RESET_N
image: /assets/engineering-notes-c-20261208/som-gpio-active-low-reset-polarity-en.webp
social_image: /assets/engineering-notes-c-20261208/som-gpio-active-low-reset-polarity-en.webp
social_image_alt: Уровни вывода при активном и отпущенном сигнале сброса active-low
---

## Уточните источник показания

В интерфейсе дескрипторов единица означает активный сигнал. Для active-low команда сброса приводит к низкому уровню на GPIO. Напряжение на осциллографе, необработанное состояние и логическое чтение относятся к разным слоям.

## Проследите цепь до потребителя

Отметьте вывод SoC, инверторы, преобразователи уровня и вход сброса. Проверьте полярность в дереве устройств для этой ревизии. При разных уровнях на концах изучите промежуточный каскад. Для открытого стока при отпускании важны подтяжка и питание.

```bash
gpioinfo --version
gpioinfo --help
gpioinfo
```

![Уровни вывода при активном и отпущенном сигнале сброса active-low](/assets/engineering-notes-c-20261208/som-gpio-active-low-reset-polarity-en.webp)

## Посмотрите штатный запуск

Через gpioinfo определите линию и её владельца. Измерьте активацию и отпускание сброса на выводе периферии при обычном запуске. При задержке проверьте подтяжку и очерёдность питания. Не перехватывайте занятую драйвером линию для такой проверки.

Предположим, сброс с открытым стоком подтянут к питанию периферии 1,8 В. После отпускания GPIO напряжение на выводе может оставаться около нуля до подъёма питания. Запишите оба сигнала одновременно.

## Источники и дополнительные материалы

- [Linux · GPIO Descriptor Consumer Interface](https://docs.kernel.org/driver-api/gpio/consumer.html)
- [libgpiod · gpioinfo](https://libgpiod.readthedocs.io/en/v2.3.1/gpioinfo.html)
- [Руководство Rockchip GPIO: ядро, U-Boot, отладка, приостановка и прерывания](/ru/articles/068-rockchip-gpio/)
