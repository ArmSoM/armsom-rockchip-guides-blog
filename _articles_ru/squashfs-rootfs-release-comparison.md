---
title: Хеши образов SquashFS различаются. Что изменилось в корневой файловой системе?
description: Сравниваем суперблоки, каталоги и отдельные файлы без монтирования образа.
excerpt: Сравниваем суперблоки, каталоги и отдельные файлы без монтирования образа.
translation_key: squashfs-rootfs-release-comparison
slug: squashfs-rootfs-release-comparison
lang: ru
date: '2026-12-08'
author: ArmSoM Editorial
category: linux
products: []
tags:
- SquashFS
- rootfs
- firmware
image: /assets/engineering-notes-20261208/squashfs-rootfs-release-comparison.webp
social_image: /assets/engineering-notes-20261208/squashfs-rootfs-release-comparison-share.webp
social_image_alt: 'Три уровня проверки прошивки: образ, метаданные каталога и содержимое файла'
---

Разные хеши подтверждают различие байтов сжатых образов. При приёмке полезнее проверить конкретное предположение: изменился ли, например, файл с версией системы?

## Определите формат образа

Командой unsquashfs -s получите сведения о сжатии, размере блока и времени создания. Затем сравните пути и права в списках. Из полного образа диска, Android sparse или OTA-пакета сначала извлеките нужную файловую систему.

```bash
set -e -o pipefail
sha256sum rootfs-{a,b}.sqfs
for img in rootfs-{a,b}.sqfs; do
  unsquashfs -s "$img"
  unsquashfs -ll "$img" > "$img.list"
done
diff -u rootfs-{a,b}.sqfs.list || test "$?" -eq 1
```

![Три уровня проверки прошивки: образ, метаданные каталога и содержимое файла](/assets/engineering-notes-20261208/squashfs-rootfs-release-comparison.webp)

## Сравните содержимое файла

Выберите обычный файл в обоих списках. Ключ -cat передаст его содержимое утилите хеширования без записи на устройство. Если etc/os-release является ссылкой, найдите её цель. Проверяйте успешность всего конвейера: пустой поток тоже даёт правдоподобный хеш.

Убедитесь, что usr/lib/os-release есть в обоих списках. Если его нет, возьмите известный исполняемый файл или конфигурацию по одному и тому же относительному пути.

```bash
set -e -o pipefail
for img in rootfs-{a,b}.sqfs; do
  printf '%s: ' "$img"
  unsquashfs -cat "$img" usr/lib/os-release | sha256sum
done
```

## Оформите результат

Отдельно укажите хеши образов, различия метаданных и хеши выбранных файлов. Совпадение подтверждает одинаковое содержимое проверенного файла. Права, ссылки, расширенные атрибуты и остальные настройки требуют отдельного сравнения.

## Технические источники и материалы

- [Squashfs tools · unsquashfs](https://github.com/plougher/squashfs-tools)
- [Linux_Diff_Firmware: дифференциальное OTA-обновление Rockchip](/ru/articles/rockchip-tool-diff-firmware/)
