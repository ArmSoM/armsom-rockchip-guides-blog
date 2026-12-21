---
title: На Sige5 установили большую microSD. Почему корневой раздел Armbian остался на 8 ГиБ?
description: Сравните ёмкость карты, корневого раздела и ext4. Первый большой перепад укажет, на каком уровне искать причину.
excerpt: Сравните ёмкость карты, корневого раздела и ext4. Первый большой перепад укажет, на каком уровне искать причину.
translation_key: sige5-armbian-ext4-sd-card-capacity
slug: sige5-armbian-ext4-sd-card-capacity
lang: ru
date: '2026-12-14'
author: ArmSoM Editorial
category: storage
products:
- Sige5
tags:
- Sige5
- Armbian
- ext4
image: /assets/engineering-notes-e-20261214/sige5-armbian-ext4-sd-card-capacity-en.webp
social_image: /assets/engineering-notes-e-20261214/sige5-armbian-ext4-sd-card-capacity-en.webp
social_image_alt: В примере основной перепад виден между картой и разделом. Размеры округлены.
---

## Убедитесь, что проверяете карту

На Sige5 посмотрите источник монтирования корня через `findmnt`. Если это NVMe, вывод df относится к другому диску. Пример рассчитан на ext4 прямо на разделе. При наличии LVM или шифрования добавьте промежуточные уровни.

## Сопоставьте три числа

У карты на 59,5 ГиБ раздел занимает 8 ГиБ, а файловая система — 7,8 ГиБ. Проверьте соседние разделы и наличие свободного участка сразу после корневого. Если раздел уже занимает 58 ГиБ, а ext4 по-прежнему 7,8 ГиБ, проверьте этап расширения файловой системы.

Приведите единицы к одной системе. Номинальные 64 ГБ равны примерно 59,6 ГиБ. Этим не объяснить раздел в 8 ГиБ. Команды выводят байты. Сравните SIZE из `lsblk` с общим объёмом в df.

![В примере основной перепад виден между картой и разделом. Размеры округлены.](/assets/engineering-notes-e-20261214/sige5-armbian-ext4-sd-card-capacity-en.webp)

*В примере основной перепад виден между картой и разделом. Размеры округлены.*

```bash
findmnt -no SOURCE,FSTYPE /
lsblk -b -o NAME,TYPE,SIZE,FSTYPE,MOUNTPOINTS
df -B1 -T /
```

## Сохраните границы

Сделайте резервную копию, запишите начальный и конечный секторы и источник монтирования. `resize2fs` меняет размер только файловой системы. При растяжении до конца карты можно затронуть раздел восстановления. Используйте процедуру для своего образа и повторите проверку.

**Почему Avail существенно меньше Size?**

Посмотрите Used и резерв блоков ext4. Для проверки расширения сопоставляйте полные размеры. На свободное место влияют и журналы, и файлы приложений.

## Документация и другие материалы

- [ArmSoM Sige5 · Страница продукта](https://www.armsom.org/sige5) · [Документация платы](https://docs.armsom.org/armsom-sige5)
- [С какого накопителя работает Armbian на ArmSoM Sige5?](/ru/articles/sige5-identify-root-filesystem/)
- [Linux · lsblk](https://manpages.debian.org/trixie/util-linux/lsblk.8.en.html)
- [e2fsprogs · resize2fs](https://manpages.debian.org/trixie/e2fsprogs/resize2fs.8.en.html)
