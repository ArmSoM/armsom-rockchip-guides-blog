---
title: Как найти несовпадающий экземпляр HAL при переносе Android BSP
description: Проследите первое невыполненное требование от матрицы framework до итогового манифеста устройства.
excerpt: Проследите первое невыполненное требование от матрицы framework до итогового манифеста устройства.
translation_key: android-vintf-hal-instance-diagnosis
slug: android-vintf-hal-instance-diagnosis
lang: ru
date: '2026-12-08'
author: ArmSoM Editorial
category: android
products: []
tags:
- Android
- VINTF
- HAL
image: /assets/engineering-notes-c-20261208/android-vintf-hal-instance-diagnosis-en.webp
social_image: /assets/engineering-notes-c-20261208/android-vintf-hal-instance-diagnosis-en.webp
social_image_alt: Сопоставление требования к экземпляру HAL с объявлением в манифесте устройства
---

## Запишите полное имя

Сохраните версии system, vendor и ODM и первое сообщение о несовместимости. Выпишите пакет, версию, интерфейс и экземпляр. Слова camera или audio могут встречаться в именах разных служб. Версия формата VINTF и версия HAL имеют разный смысл.

## Сопоставьте требование и декларацию

Матрица framework описывает требования к устройству. Манифест устройства объединяет объявления vendor, ODM и подходящих фрагментов. Проверяйте итоговые файлы для конкретных SKU и уровня FCM. Если требуется экземпляр default, одного экземпляра external того же интерфейса недостаточно.

```bash
adb shell getprop ro.build.fingerprint
adb shell getprop ro.vendor.build.fingerprint
adb shell getprop ro.boot.product.hardware.sku
adb shell ls /vendor/etc/vintf
adb shell ls /odm/etc/vintf
adb shell ls /system/etc/vintf
```

![Сопоставление требования к экземпляру HAL с объявлением в манифесте устройства](/assets/engineering-notes-c-20261208/android-vintf-hal-instance-diagnosis-en.webp)

## Проверьте работающую службу

Убедитесь, что образы system и vendor образуют поддерживаемую пару. Выполните проверку VINTF данной ветки. Служба из корректного манифеста может не запуститься: проверьте упаковку реализации, журнал запуска и имя, которое запросил клиент.

Передайте коллеге требование из матрицы, соответствующую запись итогового манифеста и имя службы во время работы. По ним можно выбрать между исправлением декларации, проверкой запуска службы и исправлением запроса клиента.

## Источники и дополнительные материалы

- [AOSP · VINTF](https://source.android.com/docs/core/architecture/vintf)
- [AOSP · Manifests](https://source.android.com/docs/core/architecture/vintf/objects)
- [AOSP · Matching rules](https://source.android.com/docs/core/architecture/vintf/match-rules)
- [Выбор Android SDK для Rockchip: полный SDK, SSI и GRF](/ru/articles/rockchip-android-sdk-ssi-grf-selection/)
