---
title: На SPI NAND растёт corrected_bits. Пора ли менять память?
description: При проверке микросхемы серии W25N сравните три показателя одного раздела MTD до и после чтения.
excerpt: При проверке микросхемы серии W25N сравните три показателя одного раздела MTD до и после чтения.
translation_key: spi-nand-mtd-ecc-counter-deltas
slug: spi-nand-mtd-ecc-counter-deltas
lang: ru
date: '2026-12-08'
last_modified_at: '2026-12-10'
author: ArmSoM Editorial
category: storage
products: []
tags:
- SPI NAND
- ECC
- MTD
image: /assets/engineering-notes-d-20261208/spi-nand-mtd-ecc-counter-deltas-en.webp
social_image: /assets/engineering-notes-d-20261208/spi-nand-mtd-ecc-counter-deltas-en.webp
social_image_alt: За этот интервал MTD только счётчик исправленных битов вырос на шесть.
---

## Определите область учёта

Сопоставьте имя раздела из /proc/mtd с name и type у mtdX. Соседний номер может относиться к другому разделу или чипу. corrected_bits считает исправленные биты, ecc_failures — неисправимые события ECC, bad_blocks — дефектные блоки. Это разные единицы.

## Выделите интервал

В пределах одной загрузки запишите раздел, диапазон и объём чтения, время обоих замеров. Если corrected_bits вырос с 17 до 23, ecc_failures остался нулевым, а bad_blocks равен двум в обоих замерах, за интервал исправлены шесть битов. Два блока уже были учтены раньше.

![За этот интервал MTD только счётчик исправленных битов вырос на шесть.](/assets/engineering-notes-d-20261208/spi-nand-mtd-ecc-counter-deltas-en.webp)

*За этот интервал MTD только счётчик исправленных битов вырос на шесть.*

```bash
cat /proc/mtd
m=/sys/class/mtd/mtd0
for key in name type corrected_bits ecc_failures bad_blocks; do
  if [ -r "$m/$key" ]; then
    printf '%s: ' "$key"
    cat "$m/$key"
  fi
done
```

## Когда изучать сбой

Если растёт число неисправимых событий и приложение получает ошибку чтения, сохраните смещения, журнал ядра и настройки контроллера. Сверьте требования ECC по документации на конкретную микросхему. Учитывайте фоновое чтение. Сам по себе накопленный счётчик исправлений не даёт остаточный срок службы.

Шесть исправленных битов могли относиться к разным страницам, шагам ECC или чтениям. Для оценки запаса по пределу исправления одного шага нужны более детальные данные контроллера.

**На двух NAND исправлено ещё по шесть бит. Какая из них надёжнее?**

Запишите объём чтения. Например, плата A прочла 16 МиБ, а B — 128 МиБ. Приращение «+6» получено при разной нагрузке. Сначала выровняйте диапазон чтения, число повторов и настройки ECC, затем раздельно сравните приращения счётчиков исправленных и неисправимых ошибок.

## Источники и дополнительные материалы

- [Linux · MTD sysfs ABI](https://www.kernel.org/doc/Documentation/ABI/testing/sysfs-class-mtd)
- [Rockchip Flash AVL: SPI NOR, SPI NAND и SLC](/ru/articles/028-rockchip-flash-avl/)
