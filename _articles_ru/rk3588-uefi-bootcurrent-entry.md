---
title: Какая запись UEFI загрузила RK3588? От BootCurrent до раздела EFI
description: Сопоставляем запись загрузки с разделом GPT и файлом загрузчика в Linux.
excerpt: Сопоставляем запись загрузки с разделом GPT и файлом загрузчика в Linux.
translation_key: rk3588-uefi-bootcurrent-entry
slug: rk3588-uefi-bootcurrent-entry
lang: ru
date: '2026-12-08'
author: ArmSoM Editorial
category: linux
products: []
tags:
- RK3588
- UEFI
- GPT
image: /assets/engineering-notes-20261208/rk3588-uefi-bootcurrent-entry.webp
social_image: /assets/engineering-notes-20261208/rk3588-uefi-bootcurrent-entry-share.webp
social_image_alt: Сопоставление записи BootCurrent с разделом EFI по идентификатору GPT
---

При одновременном наличии eMMC и NVMe успешный старт не указывает выбранную запись. Прочитайте переменные прошивки и найдите соответствующий раздел. Смонтированную корневую систему учитывайте отдельно.

## Прочитайте выбранную запись

Проверьте наличие /sys/firmware/efi и запустите efibootmgr -v. BootCurrent показывает выбранную запись, BootOrder — обычный порядок попыток. BootNext задаёт разовый выбор и после загрузки может быть очищен.

```bash
test -d /sys/firmware/efi && efibootmgr -v
lsblk -o NAME,PARTUUID,FSTYPE,MOUNTPOINTS
```

![Сопоставление записи BootCurrent с разделом EFI по идентификатору GPT](/assets/engineering-notes-20261208/rk3588-uefi-bootcurrent-entry.webp)

## Найдите раздел на диске

Если BootCurrent равен 0004, а BootOrder — 0001,0004, откройте строку Boot0004. Для пути HD(...,GPT,...)/File(...) сравните идентификатор GPT с PARTUUID из lsblk. Запишите имя загрузчика. UUID файловой системы — отдельный идентификатор.

У клонов полного диска могут совпадать PARTUUID. Сверьте путь контроллера, физический слот и серийные номера накопителей и отметьте дубликаты в отчёте.

## Уточните границы вывода

Сохраните время, номер записи, раздел и путь к файлу. У фирменного пути может не быть однозначного соответствия разделу. Раздел EFI не указывает место хранения ранней прошивки или корневой раздел, выбранный позднее.

## Технические источники и материалы

- [efibootmgr · UEFI Boot Manager](https://github.com/rhboot/efibootmgr)
- [Rockchip UEFI: руководство разработчика](/ru/articles/207-rockchip-uefi/)
