---
title: Ошибка hidl-gen при сборке Android для Rockchip. Как найти нужный файл?
description: Если сборка заканчивается сообщением «hidl-gen compilation failed check above errors», найдите команду, которая завершилась с ошибкой. Путь можно восстановить по ключам -r и полному имени интерфейса.
excerpt: Если сборка заканчивается сообщением «hidl-gen compilation failed check above errors», найдите команду, которая завершилась с ошибкой. Путь можно восстановить по ключам -r и полному имени интерфейса.
translation_key: android-hidl-gen-package-root-build-error
slug: android-hidl-gen-package-root-build-error
lang: ru
date: '2026-12-14'
author: ArmSoM Editorial
category: android
products: []
tags:
- Android
- HIDL
- Rockchip
image: /assets/engineering-notes-e-20261214/android-hidl-gen-package-root-build-error-en.webp
social_image: /assets/engineering-notes-e-20261214/android-hidl-gen-package-root-build-error-en.webp
social_image_alt: Корень пакета и версия определяют путь к ICapture.hal.
---

## Выделите одну задачу

В ветках Android для Rockchip с HIDL параллельная сборка перемешивает сообщения. Найдите выходной файл в строке FAILED и первое сообщение об ошибке именно этого запуска `hidl-gen`. Сохраните имя пакета, версию, номер строки и все параметры -r.

## Восстановите путь вручную

В учебном примере для `vendor.demo.camera@1.0::ICapture` задан ключ `-r vendor.demo:vendor/demo/interfaces`. Замените `vendor.demo` каталогом справа и добавьте camera, 1.0 и `ICapture.hal`. Из корня исходников проверьте объявления и импорт, подставив реальный путь.

![Корень пакета и версия определяют путь к ICapture.hal.](/assets/engineering-notes-e-20261214/android-hidl-gen-package-root-build-error-en.webp)

*Корень пакета и версия определяют путь к ICapture.hal.*

```bash
grep -nE -C 3 'hidl-gen|ERROR:|FAILED:' build.log
grep -nE '^[[:space:]]*(package|import)[[:space:]]' \
  vendor/demo/interfaces/camera/1.0/ICapture.hal
```

## Уточните причину

Если файл есть, проверьте регистр букв и объявление package. Для ошибки в import повторите разбор с корнем импортируемого пакета. При несовпадении хеша зафиксированного интерфейса сравните его файл и `current.txt` с веткой выпуска.

Если есть каталог camera/1.1, а ошибка указывает на camera/1.0, найдите импорт версии 1.0 и сверьте манифест продукта. Переименование каталога 1.1 не восстановит объявления и контракт старой версии.

**Можно просто добавить хеш в `current.txt`?**

Сначала проверьте совместимость. Несовместимое изменение опубликованного интерфейса требует новой версии. Запись хеша может скрыть смешение веток.

## Документация и другие материалы

- [Rockchip Android GMS: настройка, сертификационные тесты и устранение ошибок](/ru/articles/265-rockchip-android-gms-configuration/)
- [AOSP · Interfaces and packages](https://source.android.com/docs/core/architecture/hidl/interfaces)
- [AOSP · Interface hashing](https://source.android.com/docs/core/architecture/hidl/hashing)
