---
title: Сколько прослужит eMMC? Как читать оценки EXT_CSD и PRE_EOL_INFO
description: Записывайте два диапазона износа и предупреждение о резервных блоках без пересчёта в дни работы.
excerpt: Записывайте два диапазона износа и предупреждение о резервных блоках без пересчёта в дни работы.
translation_key: emmc-ext-csd-life-estimate-bands
slug: emmc-ext-csd-life-estimate-bands
lang: ru
date: '2026-12-08'
author: ArmSoM Editorial
category: storage
products: []
tags:
- eMMC
- EXT_CSD
- PRE_EOL_INFO
image: /assets/engineering-notes-c-20261208/emmc-ext-csd-life-estimate-bands-en.webp
social_image: /assets/engineering-notes-c-20261208/emmc-ext-csd-life-estimate-bands-en.webp
social_image_alt: Отдельные диапазоны типов A и B рядом с состоянием резерва eMMC
---

## Определите накопитель

Проверьте lsblk, затем тип и CID в sysfs. Читайте EXT_CSD у целого устройства MMC. Картридер с microSD тоже может получить имя mmcblk0. Пример только читает показатели и не меняет настройки.

## Читайте диапазоны

Поддерживающие устройства сообщают оценки типов A и B. Код 0x01 соответствует использованному ресурсу в диапазоне 0–10%, 0x02 — 10–20%. Ноль означает неопределённое значение. Соответствие типов областям памяти уточняйте по документации чипа. Сумма и среднее двух полей не дают остаточного ресурса.

```bash
lsblk -o NAME,TYPE,SIZE,MODEL
cat /sys/block/mmcblk0/device/type
cat /sys/block/mmcblk0/device/cid
sudo mmc extcsd read /dev/mmcblk0 | grep -Ei 'life.*time|pre.?eol'
```

![Отдельные диапазоны типов A и B рядом с состоянием резерва eMMC](/assets/engineering-notes-c-20261208/emmc-ext-csd-life-estimate-bands-en.webp)

## Оформите наблюдение

При A=0x02, B=0x01 и PRE_EOL_INFO=0x01 запишите оба диапазона и нормальное состояние резерва. Уровни normal, warning и urgent относятся к резервным блокам. Сравнивайте снимки одного CID с нагрузкой, ошибками и резервными копиями. Переход диапазона не определяет дату замены.

Если при двух замерах с интервалом в месяц A=0x02, оба результата попали в один диапазон. Износ внутри него мог вырасти. Сохраняйте даты, CID, A, B, PRE_EOL и нагрузку, чтобы объяснить последующий переход.

## Источники и дополнительные материалы

- [Linux mmc-utils · EXT_CSD](https://kernel.googlesource.com/pub/scm/utils/mmc/mmc-utils/+/c6692d5f9bf1ab6fbf5694a0b61477621cc4d016/mmc_cmds.c)
- [Как оценить суточную запись журналов на eMMC терминала Rockchip](/ru/articles/rockchip-emmc-log-write-budget/)
