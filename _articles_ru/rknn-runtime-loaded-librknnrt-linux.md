---
title: Какую librknnrt.so загрузил процесс Linux после обновления RKNN Runtime?
description: На ArmSoM Sige7 библиотека RKNN Runtime может быть и в каталоге программы, и в системе. Выполните один запуск модели и проверьте файл, отображённый в память рабочего процесса.
excerpt: На ArmSoM Sige7 библиотека RKNN Runtime может быть и в каталоге программы, и в системе. Выполните один запуск модели и проверьте файл, отображённый в память рабочего процесса.
translation_key: rknn-runtime-loaded-librknnrt-linux
slug: rknn-runtime-loaded-librknnrt-linux
lang: ru
date: '2026-12-14'
author: ArmSoM Editorial
category: ai
products:
- Sige7
tags:
- RKNN
- librknnrt.so
- RK3588
image: /assets/engineering-notes-e-20261214/rknn-runtime-loaded-librknnrt-linux-en.webp
social_image: /assets/engineering-notes-e-20261214/rknn-runtime-loaded-librknnrt-linux-en.webp
social_image_alt: Две области относятся к одному файлу. У новой копии на диске другой inode.
---

## Выберите процесс

Загрузкой модели может заниматься дочерний процесс. Укажите его PID, если у вас есть права на проверку. В контейнере используйте те же пространства имён PID и монтирования. Запишите время запуска на случай перезапуска.

## Сравните отображения и зависимости

В maps указаны права, устройство, inode и путь. Группируйте записи по устройству и inode, поскольку код и данные часто занимают разные области. `readelf` показывает зависимости и пути поиска исполняемого файла. Плагин может загрузить библиотеку через `dlopen` без записи `NEEDED` в основной программе.

![Две области относятся к одному файлу. У новой копии на диске другой inode.](/assets/engineering-notes-e-20261214/rknn-runtime-loaded-librknnrt-linux-en.webp)

*Две области относятся к одному файлу. У новой копии на диске другой inode.*

```bash
read -r -p 'PID: ' pid
grep -F 'librknnrt.so' "/proc/$pid/maps"
readelf -d "/proc/$pid/exe" | grep -E 'NEEDED|RPATH|RUNPATH'
read -r -p 'Library path: ' lib
stat -Lc '%Hd %Ld %i' -- "$lib" |
  while read -r major minor inode; do
    printf 'dev=%02x:%02x inode=%s\n' "$major" "$minor" "$inode"
  done
```

Во втором запросе укажите абсолютный путь из maps без отметки `(deleted)`. Команда GNU stat и последующий вывод приводят номер устройства к шестнадцатеричному виду. Если файла по этому пути уже нет, зафиксируйте это.

## Проверьте старую копию

При замене файла процесс может сохранить старое отображение. Если видите `(deleted)`, запишите строку и сравните устройство и inode с текущим файлом по этому пути. После планового перезапуска повторите тест с тем же входом и запишите отображения и версию.

**Одинаковый путь означает ту же версию?**

Путь можно использовать повторно. Сверьте контрольную сумму с выпуском и версию RKNN API в приложении. Версию драйвера запишите отдельно.

## Документация и другие материалы

- [ArmSoM Sige7 · Страница продукта](https://www.armsom.org/sige7) · [Документация платы](https://docs.armsom.org/armsom-sige7)
- [RKNN Runtime C API V2.5.0 — Платформы, заголовки и компоновка](/ru/articles/rknn-v250-runtime-api-overview-linking/)
- [Linux · proc_pid_maps](https://manpages.debian.org/trixie/manpages/proc_pid_maps.5.en.html)
- [glibc · ld.so](https://manpages.debian.org/trixie/manpages/ld.so.8.en.html)
- [GNU coreutils · stat](https://manpages.debian.org/trixie/coreutils/stat.1.en.html)
