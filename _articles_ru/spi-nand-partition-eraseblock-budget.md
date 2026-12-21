---
title: Поместится ли образ 15,5 МиБ в раздел SPI NAND на 16 МиБ?
description: При блоке стирания 128 КиБ и резерве в пять блоков остаётся 15,375 МиБ. Для образа 15,5 МиБ не хватает одного блока.
excerpt: При блоке стирания 128 КиБ и резерве в пять блоков остаётся 15,375 МиБ. Для образа 15,5 МиБ не хватает одного блока.
translation_key: spi-nand-partition-eraseblock-budget
slug: spi-nand-partition-eraseblock-budget
lang: ru
date: '2026-12-15'
author: ArmSoM Editorial
category: storage
products:
- CM1
tags:
- SPI NAND
- MTD
- UBI
image: /assets/fae-engineering-20261215/spi-nand-partition-eraseblock-budget-en.webp
social_image: /assets/fae-engineering-20261215/spi-nand-partition-eraseblock-budget-en.webp
social_image_alt: Из 128 блоков после резерва остаётся 123, а образу нужно 124.
---

## Уточните размер блока

На SLC NAND или SPI NAND с MTD найдите раздел в `/proc/mtd`. Замените `mtd0` его номером. Значение `erasesize` в sysfs указано в байтах. Расчёт относится к этой схеме NAND и не переносится напрямую на eMMC или SPI NOR.

## Считайте целыми блоками

Руководство советует оставлять три-четыре блока на раздел. При размере свыше 10 МБ ориентир равен четырём блокам плюс один процент от общего числа. В примере для 128 блоков взят резерв пять. Образ занимает 124 блока, вместе с резервом нужно 129 без учёта файловой системы.

```bash
cat /proc/mtd
cat /sys/class/mtd/mtd0/erasesize
```

![Из 128 блоков после резерва остаётся 123, а образу нужно 124.](/assets/fae-engineering-20261215/spi-nand-partition-eraseblock-budget-en.webp)

*Из 128 блоков после резерва остаётся 123, а образу нужно 124.*

## Проверьте конец микросхемы

Последние четыре физических блока всего устройства отведены под общую таблицу дефектов. Завершите последний пользовательский раздел до неё. Выровняйте начала разделов по блокам и учтите рост образа. Для UBI пересчитайте доступные логические блоки.

В проекте с CM1 сначала подтвердите наличие сырой NAND. При переходе со 128 на 256 КиБ в разделе останется 64 блока. Пересчитайте резерв.

**Достаточно успешной записи на одном образце?**

Проверьте разные распределения дефектных блоков и максимальные образы обновления и восстановления. Один образец не охватывает всю партию.

## Документация и другие материалы

- Rockchip · Linux Flash Open Source Solution V3.22.0 · RK-KF-YF-314 · с. 17
- [ArmSoM CM1](https://www.armsom.org/cm1) · [CM1 Документация платы](https://docs.armsom.org/armsom-cm1)
- [На SPI NAND растёт corrected_bits. Пора ли менять память?](/ru/articles/spi-nand-mtd-ecc-counter-deltas/)
- [Linux · UBI](https://docs.kernel.org/filesystems/ubifs.html)
