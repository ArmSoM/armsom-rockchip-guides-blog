---
title: Почему ёмкость UFS на RK3576 завышена в восемь раз? Пример YMUS9B2TE3A2C1
description: На заказной плате сначала прочитайте число байтов логического устройства через blockdev --getsize64. Умножение результата --getsz на 4096 может завысить ответ в восемь раз.
excerpt: На заказной плате сначала прочитайте число байтов логического устройства через blockdev --getsize64. Умножение результата --getsz на 4096 может завысить ответ в восемь раз.
translation_key: rk3576-ufs-512-sector-count-4k-blocks
slug: rk3576-ufs-512-sector-count-4k-blocks
lang: ru
date: '2026-12-14'
author: ArmSoM Editorial
category: storage
products: []
tags:
- RK3576
- UFS
- YMUS9B2TE3A2C1
image: /assets/engineering-notes-e-20261214/rk3576-ufs-512-sector-count-4k-blocks-en.webp
social_image: /assets/engineering-notes-e-20261214/rk3576-ufs-512-sector-count-4k-blocks-en.webp
social_image_alt: Два счётчика дают одинаковый объём при правильном выборе единиц.
---

## Свяжите маркировку с устройством

В перечне Rockchip для этой детали указано 256 ГБ. Сверьте спецификацию сборки и определите пользовательский LUN по журналу загрузки и адресу SCSI. Тип накопителя каждой серийной платы проверяйте отдельно.

## Две единицы счёта

Пусть `--getsz` вернул 500 000 000, а `--getss` — 4096. Первый параметр считает единицы по 512 байт, второй сообщает размер логического сектора. Получаем 256 000 000 000 байт, около 238,42 ГиБ, или 62 500 000 блоков по 4 КиБ.

![Два счётчика дают одинаковый объём при правильном выборе единиц.](/assets/engineering-notes-e-20261214/rk3576-ufs-512-sector-count-4k-blocks-en.webp)

*Два счётчика дают одинаковый объём при правильном выборе единиц.*

## Сохраняйте результат в байтах

Введите путь ко всему проверяемому LUN. Сравните `--getsz` × 512 с `--getsize64`. Отдельно запишите размеры раздела, файловой системы и свободного места.

```bash
lsblk -b -o NAME,TYPE,HCTL,SIZE,LOG-SEC,MODEL
read -r -p 'LUN path: ' dev
sudo blockdev --getsz "$dev"
sudo blockdev --getss "$dev"
sudo blockdev --getsize64 "$dev"
```

Добавьте проверку в акт приёмки. Разделите байты на размер логического сектора, чтобы получить число логических блоков. Обратное умножение должно вернуть исходный объём. При расхождении ровно в восемь раз сначала проверьте единицы в формуле.

**Обязано ли устройство на 256 ГБ показать именно это значение?**

Для расчёта взяты круглые числа. Объём пользовательского LUN, другие LUN и резерв проверяют по настройкам конкретной партии.

## Документация и другие материалы

- [YMUS9B2TE3A2C1 и YMUS9B4TF2D1C1 на RK3576: чем различается питание двух микросхем UFS](/ru/articles/rk3576-ymtc-ufs-power-rails/)
- [Rockchip UFS AVL: справочник выбора компонентов для RK3576](/ru/articles/030-rockchip-ufs-avl/)
- [util-linux · blockdev](https://manpages.debian.org/trixie/util-linux/blockdev.8.en.html)
- [util-linux · lsblk](https://manpages.debian.org/trixie/util-linux/lsblk.8.en.html)
