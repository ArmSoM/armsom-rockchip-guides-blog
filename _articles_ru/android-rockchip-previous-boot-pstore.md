---
title: Где искать предыдущую панику ядра после перезапуска Android на Rockchip
description: Сохраните записи pstore отдельно от журнала нового запуска при периодических перезагрузках.
excerpt: Сохраните записи pstore отдельно от журнала нового запуска при периодических перезагрузках.
translation_key: android-rockchip-previous-boot-pstore
slug: android-rockchip-previous-boot-pstore
lang: ru
date: '2026-12-08'
author: ArmSoM Editorial
category: android
products: []
tags:
- Android
- ramoops
- pstore
image: /assets/engineering-notes-c-20261208/android-rockchip-previous-boot-pstore-en.webp
social_image: /assets/engineering-notes-c-20261208/android-rockchip-previous-boot-pstore-en.webp
social_image_alt: Сохранённая запись сбоя и новый журнал ядра относятся к разным загрузкам
---

## Сначала скопируйте записи

На отладочном устройстве с разрешённым доступом проверьте /sys/fs/pstore вскоре после запуска. При настроенном ramoops там могут быть dmesg-ramoops-N и записи консоли. Сохраните их имена, идентификатор сборки и время сбора. N обозначает слот записи и не является номером загрузки.

## Разделите две загрузки

Текущий dmesg обычно начинается с запуска работающего ядра. Из сохранённой записи выделите первую аномалию, стек и последние строки, сопоставьте с причиной сброса и последовательной консолью. Последний напечатавший драйвер не обязательно виноват. Относительные метки сравнивайте в пределах одной загрузки.

```bash
adb shell getprop ro.build.fingerprint
adb shell getprop ro.boot.bootreason
adb shell ls -la /sys/fs/pstore
adb pull /sys/fs/pstore ./pstore-capture
```

![Сохранённая запись сбоя и новый журнал ядра относятся к разным загрузкам](/assets/engineering-notes-c-20261208/android-rockchip-previous-boot-pstore-en.webp)

## Если каталог пуст

Проверьте параметры ядра, резерв памяти, архивирование и права чтения. Жёсткое отключение питания может стереть RAM. При отсутствии записи отметьте пробел и сохраните внешнюю консоль. Чистый журнал следующего запуска сам по себе не объясняет предыдущий сброс.

Если сохранилась лишь запись консоли, отметьте последнее полное сообщение и место обрыва. Такие обрывы бывают и при потере питания или сбросе сторожевым таймером. Сопоставьте запись с данными о причине сброса.

## Источники и дополнительные материалы

- [Linux · Ramoops oops/panic logger](https://docs.kernel.org/admin-guide/ramoops.html)
- [Система журналов Rockchip Android: исключения, kernel panic и управление журналами](/ru/articles/258-rockchip-android-log-system/)
