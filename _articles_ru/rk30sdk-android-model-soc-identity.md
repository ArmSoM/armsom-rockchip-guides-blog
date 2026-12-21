---
title: Android показывает rockchip rk30sdk. Как определить реальную SoC платы?
description: Сопоставьте имя продукта, свойства Android, дерево устройств и ревизию печатной платы.
excerpt: Сопоставьте имя продукта, свойства Android, дерево устройств и ревизию печатной платы.
translation_key: rk30sdk-android-model-soc-identity
slug: rk30sdk-android-model-soc-identity
lang: ru
date: '2026-12-08'
author: ArmSoM Editorial
category: android
products: []
tags:
- Android
- rk30sdk
- Device Tree
image: /assets/engineering-notes-c-20261208/rk30sdk-android-model-soc-identity-en.webp
social_image: /assets/engineering-notes-c-20261208/rk30sdk-android-model-soc-identity-en.webp
social_image_alt: Имя изделия, дерево устройств и перечень установленных компонентов как источники идентификации
---

## Сохраните исходные идентификаторы

Модель в информации об устройстве может задаваться конфигурацией сборки. Запишите rk30sdk, платформу платы, отпечаток сборки и маркировку PCB. В новых версиях может быть заполнено ro.soc.model. Пустое свойство на старой системе не указывает конкретный кристалл.

## Прочитайте загруженное дерево

Корневой compatible содержит разделённые нулевыми байтами строки, обычно от конкретной платы до общих совместимых платформ. Пример выводит их построчно при наличии прав. Дерево отражает ожидания прошивки; в переносимом образе оно тоже может оказаться неверным.

```bash
adb shell getprop ro.product.model
adb shell getprop ro.board.platform
adb shell getprop ro.soc.model
adb shell getprop ro.build.fingerprint
adb exec-out cat /sys/firmware/devicetree/base/compatible | tr '\000' '\n'
```

![Имя изделия, дерево устройств и перечень установленных компонентов как источники идентификации](/assets/engineering-notes-c-20261208/rk30sdk-android-model-soc-identity-en.webp)

## Сопоставьте со сборочной документацией

По обозначению изделия, ревизии платы и перечню компонентов найдите схему. Сравните её с деревом и свойством SoC. Храните отдельно имя продукта, заявленную платформу и подтверждённую маркировку. При расхождениях уточните версию платы до выбора документации.

Если две платы показывают rk30sdk, а ревизии PCB различаются, заведите две карточки. Свойства системы и дерево устройств могут происходить из одной прошивки. Проверьте совпавшие строки по установленному компоненту каждой платы.

## Источники и дополнительные материалы

- [Android · Build.MODEL / SOC_MODEL](https://developer.android.com/reference/android/os/Build)
- [Linux · Devicetree usage model](https://docs.kernel.org/devicetree/usage-model.html)
- [Руководство разработчика Rockchip Android Recovery](/ru/articles/248-rockchip-android-recovery/)
