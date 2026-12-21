---
title: Как посчитать экспортированные DMA-BUF в Linux без повторного учёта?
description: Определяем логический размер общих буферов камеры и дисплея по уникальным inode.
excerpt: Определяем логический размер общих буферов камеры и дисплея по уникальным inode.
translation_key: linux-dmabuf-unique-inode-accounting
slug: linux-dmabuf-unique-inode-accounting
lang: ru
date: '2026-12-08'
author: ArmSoM Editorial
category: linux
products: []
tags:
- Linux
- DMA-BUF
- inode
image: /assets/engineering-notes-20261208/linux-dmabuf-unique-inode-accounting.webp
social_image: /assets/engineering-notes-20261208/linux-dmabuf-unique-inode-accounting-share.webp
social_image_alt: Общий буфер на 4 МиБ и отдельный на 2 МиБ дают в сумме 6 МиБ
---

Несколько процессов могут держать один буфер. Суммирование по файловым дескрипторам завышает результат. Зафиксируйте время наблюдения и считайте каждый видимый объект один раз.

## Проверьте интерфейс ядра

При CONFIG_DMABUF_SYSFS_STATS каталог /sys/kernel/dmabuf/buffers может содержать отдельную запись для каждого inode. Прочитайте size и exporter_name. Если интерфейс недоступен, проверьте настройки и права; отсутствие каталога не означает нулевой расход.

```bash
root=/sys/kernel/dmabuf/buffers
for obj in "$root"/*; do
  [ -r "$obj/size" ] || continue
  bytes=$(cat "$obj/size") || continue
  exporter=$(cat "$obj/exporter_name") || continue
  printf '%s\t%s\t%s\n' "${obj##*/}" "$bytes" "$exporter"
done
```

![Общий буфер на 4 МиБ и отдельный на 2 МиБ дают в сумме 6 МиБ](/assets/engineering-notes-20261208/linux-dmabuf-unique-inode-accounting.webp)

## Посчитайте три ссылки

Два процесса используют inode 410 размером 4 МиБ, ещё один объект с inode 411 занимает 2 МиБ. По ссылкам получается 10 МиБ, по двум уникальным объектам — 6 МиБ. Не объединяйте номера inode из разных загрузок или далёких по времени снимков.

Экспортёр характеризует источник объектов, но не перечисляет всех потребителей. Если камера экспортировала восемь буферов, а дисплей импортировал три, разное число объектов в этих представлениях вполне ожидаемо.

## Сравните этапы работы

Снимите показатели до захвата, во время потока и после остановки. Сгруппируйте байты по экспортёрам. Во время обхода буферы могут исчезать. Сумма логических размеров не измеряет резидентную память, частную память процесса или остаток CMA.

## Технические источники и материалы

- [Linux kernel · DMA-BUF statistics](https://docs.kernel.org/driver-api/dma-buf.html)
- [Linux kernel · procfs](https://docs.kernel.org/filesystems/proc.html)
- [Rockchip Linux DMA-BUF: утечки памяти, IOVA и пиковое потребление](/ru/articles/084-rockchip-linux-dmabuf/)
