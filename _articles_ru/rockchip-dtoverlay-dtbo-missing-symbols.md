---
title: Не удалось применить DTBO на Rockchip. Как найти отсутствующую метку без перезагрузки?
description: При переносе dtoverlay на Sige5 скопируйте загрузочный DTB и DTBO в рабочий каталог. Проверьте ссылки и выполните слияние на копиях.
excerpt: При переносе dtoverlay на Sige5 скопируйте загрузочный DTB и DTBO в рабочий каталог. Проверьте ссылки и выполните слияние на копиях.
translation_key: rockchip-dtoverlay-dtbo-missing-symbols
slug: rockchip-dtoverlay-dtbo-missing-symbols
lang: ru
date: '2026-12-14'
author: ArmSoM Editorial
category: interfaces
products:
- Sige5
tags:
- dtoverlay
- DTBO
- Rockchip
image: /assets/engineering-notes-e-20261214/rockchip-dtoverlay-dtbo-missing-symbols-en.webp
social_image: /assets/engineering-notes-e-20261214/rockchip-dtoverlay-dtbo-missing-symbols-en.webp
social_image_alt: Ссылку i2c3 должен разрешить базовый DTB или предыдущий оверлей.
---

## Что требуется оверлею

Если устройство ссылается на `&i2c3`, внешняя ссылка обычно видна в `/__fixups__`. Выведите имена свойств с помощью `fdtget`. У оверлея с `target-path` без внешних ссылок такого узла может не быть.

## Что экспортирует базовое дерево

Найдите `i2c3` в `/__symbols__`. Если там только `i2c2`, сверьте выводы, контроллер и ревизию со схемой. Для поиска по метке проверьте, что базовое дерево собрано с генерацией символов через `dtc -@`.

![Ссылку i2c3 должен разрешить базовый DTB или предыдущий оверлей.](/assets/engineering-notes-e-20261214/rockchip-dtoverlay-dtbo-missing-symbols-en.webp)

*Ссылку i2c3 должен разрешить базовый DTB или предыдущий оверлей.*

## Повторите порядок загрузки

На машине с утилитами dtc подставьте имена копий. Передавайте оверлеи в `fdtoverlay` в порядке загрузки. Первый может добавить метку для следующего. В результате проверьте путь узла, status и настройки выводов.

```bash
fdtget -p add.dtbo /__fixups__
fdtget -p base.dtb /__symbols__
fdtget -t s base.dtb /__symbols__ i2c3
out=$(mktemp -d) &&
  fdtoverlay -i base.dtb -o "$out/merged.dtb" add.dtbo &&
  dtc -I dtb -O dts "$out/merged.dtb" > "$out/merged.dts" &&
  printf '%s\n' "$out/merged.dts"
```

Если второй слой применяется только после первого, возьмите результат первого слияния как новую базу и снова выведите символы. Сравнение списков покажет, какие метки добавлены первым слоем.

**Слияние прошло, а устройства нет?**

Сравните итоговое дерево с работающим. При совпадении узлов проверяйте подбор драйвера и журнал probe. Слияние подтверждает совместимость файлов на этом этапе.

## Документация и другие материалы

- [ArmSoM Sige5 · Страница продукта](https://www.armsom.org/sige5) · [Документация платы](https://docs.armsom.org/armsom-sige5)
- [Как перенести настройки dtoverlay из config.txt Raspberry Pi на Rockchip Linux](/ru/articles/pi-config-txt-to-rockchip-overlays/)
- [Linux · Overlay notes](https://docs.kernel.org/devicetree/overlay-notes.html)
- [Linux · Dynamic resolver](https://docs.kernel.org/devicetree/dynamic-resolution-notes.html)
- [dtc · fdtoverlay](https://github.com/dgibson/dtc/blob/main/fdtoverlay.c)
