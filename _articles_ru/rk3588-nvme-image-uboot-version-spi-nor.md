---
title: RK3588 загружает новую систему с NVMe, но версия U-Boot осталась прежней
description: После обновления Linux на Sige7 первая строка консоли может не измениться. Установите, откуда загружаются загрузчик, ядро и корневая файловая система.
excerpt: После обновления Linux на Sige7 первая строка консоли может не измениться. Установите, откуда загружаются загрузчик, ядро и корневая файловая система.
translation_key: rk3588-nvme-image-uboot-version-spi-nor
slug: rk3588-nvme-image-uboot-version-spi-nor
lang: ru
date: '2026-12-15'
author: ArmSoM Editorial
category: storage
products:
- Sige7
tags:
- RK3588
- NVMe
- SPI NOR
- U-Boot
image: /assets/fae-engineering-20261215/rk3588-nvme-image-uboot-version-spi-nor-en.webp
social_image: /assets/fae-engineering-20261215/rk3588-nvme-image-uboot-version-spi-nor-en.webp
social_image_alt: Консоль показывает сборку загрузчика, а таблица монтирования указывает активный корневой раздел.
---

## Запишите консоль с момента подачи питания

В схеме RK3588 с загрузкой из SPI NOR и системой на NVMe код BootROM читает первую ступень из NOR. Затем U-Boot инициализирует PCIe и ищет SSD. Сверьте схему со своей Sige7. Запишите версии SPL и U-Boot, выбранный пункт меню и источник ядра.

## Найдите раздел с корневой системой

Команды ниже только читают состояние. Сопоставьте источник корневой файловой системы с UUID раздела и параметрами ядра в консоли. Для overlay или составного тома проследите цепочку до физического устройства. Версия ядра не указывает источник загрузчика.

```bash
findmnt -no SOURCE,FSTYPE /
lsblk -o NAME,TYPE,PARTUUID,UUID,MOUNTPOINT
cat /proc/cmdline
cat /proc/mtd
```

![Консоль показывает сборку загрузчика, а таблица монтирования указывает активный корневой раздел.](/assets/fae-engineering-20261215/rk3588-nvme-image-uboot-version-spi-nor-en.webp)

*Консоль показывает сборку загрузчика, а таблица монтирования указывает активный корневой раздел.*

## Сверьте результат с планом обновления

Если обновлялась только корневая система, прежняя версия загрузчика ожидаема. Если поиск NVMe останавливается ещё в U-Boot, проверьте поддержку PCIe и встроенное дерево устройств этой сборки. Повторная запись Linux вряд ли поможет.

Если ядро читается с eMMC, а PARTUUID корневого раздела указывает на NVMe, замена ядра на SSD ничего не изменит. Запишите оба пути в план обновления.

**Отсутствие `/proc/mtd` исключает NOR?**

Нет. Проверьте схему, конфигурацию MTD и журнал обнаружения SPI NOR. До обновления загрузчика убедитесь, что есть резервная копия и доступен режим восстановления.

## Документация и другие материалы

- Rockchip · Dual Storage V1.4.0 · RK-KF-YF-461 · с. 3, 5, 10–11
- [ArmSoM Sige7](https://www.armsom.org/sige7) · [Sige7 Документация платы](https://docs.armsom.org/armsom-sige7)
- [Полное руководство Rockchip по двум накопителям: NOR + EMMC/NVMe, PCIe EP, упаковка и OTA](/ru/articles/102-rockchip-dual-storage/)
- [Linux · findmnt](https://man7.org/linux/man-pages/man8/findmnt.8.html)
