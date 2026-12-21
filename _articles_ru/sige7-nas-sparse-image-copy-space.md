---
title: Резервная копия на NAS с Sige7. Почему при одинаковом хеше занято на 6 ГиБ больше?
description: Два образа на ArmSoM Sige7 могут отдавать одинаковые байты и занимать разное место. Сравните длину файла и выделенное пространство с помощью GNU du.
excerpt: Два образа на ArmSoM Sige7 могут отдавать одинаковые байты и занимать разное место. Сравните длину файла и выделенное пространство с помощью GNU du.
translation_key: sige7-nas-sparse-image-copy-space
slug: sige7-nas-sparse-image-copy-space
lang: ru
date: '2026-12-14'
author: ArmSoM Editorial
category: storage
products:
- Sige7
tags:
- Sige7
- NAS
- Linux
image: /assets/engineering-notes-e-20261214/sige7-nas-sparse-image-copy-space-en.webp
social_image: /assets/engineering-notes-e-20261214/sige7-nas-sparse-image-copy-space-en.webp
social_image_alt: Длина обоих образов равна 8 ГиБ. Для копии выделено на 6 ГиБ больше.
---

## Зафиксируйте состояние

Остановите запись или используйте согласованный снимок. В примере сравниваются `disk.img` и `/mnt/backup/disk.img`. Сетевой ресурс может пересчитывать число блоков для клиента. По возможности повторите измерения на самом NAS.

## Разберите разницу между 8 и 2 ГиБ

Пропуски в разреженном файле читаются как нули и обычно не занимают блоков данных. Пусть образ длиной 8 ГиБ занимает 2 ГиБ. Если при копировании записать пропуски обычными нулями, копия может занять все 8 ГиБ при той же сумме SHA-256.

![Длина обоих образов равна 8 ГиБ. Для копии выделено на 6 ГиБ больше.](/assets/engineering-notes-e-20261214/sige7-nas-sparse-image-copy-space-en.webp)

*Длина обоих образов равна 8 ГиБ. Для копии выделено на 6 ГиБ больше.*

```bash
du -B1 --apparent-size -- disk.img /mnt/backup/disk.img
du -B1 -- disk.img /mnt/backup/disk.img
sha256sum -- disk.img /mnt/backup/disk.img
```

## Проведите пробное восстановление

Если целевая файловая система поддерживает разреженные файлы, попробуйте GNU `cp --sparse=always` с новым именем назначения. Снова проверьте размеры и хеши. До массового переноса восстановите образ в изолированной среде и проверьте таблицу разделов и важные файлы.

Для первой попытки оставьте место под полностью развёрнутый образ. Если на цели свободно 5 ГиБ, копирование файла длиной 8 ГиБ может оборваться, даже если он занимал всего 2 ГиБ.

**Вся разница приходится на пропуски?**

Влияют также сжатие, общие блоки и единица распределения. По одному выводу du нельзя определить, сколько места освободит удаление снимка.

## Документация и другие материалы

- [ArmSoM Sige7 · Страница продукта](https://www.armsom.org/sige7) · [Документация платы](https://docs.armsom.org/armsom-sige7)
- [Пользовательский проект ArmSoMNAS: модульный портативный NAS на Sige7](/ru/articles/armsomnas-sige7-portable-nas/)
- [GNU coreutils · du](https://manpages.debian.org/trixie/coreutils/du.1.en.html)
- [GNU coreutils · cp](https://manpages.debian.org/trixie/coreutils/cp.1.en.html)
