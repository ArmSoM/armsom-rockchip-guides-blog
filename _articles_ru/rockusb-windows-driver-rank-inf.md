---
title: Почему после обновления Rockchip Driver Assistant Windows выбирает прежний драйвер?
description: Проверьте INF, привязанный к подключённой плате. Сначала Windows сравнивает ранг совпадения, а при равенстве — дату и версию драйвера.
excerpt: Проверьте INF, привязанный к подключённой плате. Сначала Windows сравнивает ранг совпадения, а при равенстве — дату и версию драйвера.
translation_key: rockusb-windows-driver-rank-inf
slug: rockusb-windows-driver-rank-inf
lang: ru
date: '2026-12-14'
author: ArmSoM Editorial
category: interfaces
products: []
tags:
- RockUSB
- Windows
- PnPUtil
image: /assets/engineering-notes-e-20261214/rockusb-windows-driver-rank-inf-en.webp
social_image: /assets/engineering-notes-e-20261214/rockusb-windows-driver-rank-inf-en.webp
social_image_alt: В примере у старого пакета меньше числовой ранг, поэтому выбран он.
---

## Выберите один экземпляр устройства

Оставьте плату в одном режиме загрузки. В диспетчере устройств на вкладке «Сведения» скопируйте путь к экземпляру устройства. Вставьте его по запросу в терминале администратора в Windows 10 версии 2004 или новее. Первая команда перечисляет сторонние пакеты, вторая показывает варианты для выбранного экземпляра.

```powershell
pnputil /enum-drivers
$id = Read-Host 'Device instance path'
pnputil /enum-devices /instanceid "$id" /drivers
```

## Сравните два имени OEM

Допустим, в хранилище есть `oem14.inf` и `oem37.inf`. Второй пакет новее, но у первого меньше числовой ранг. Выиграет первый. На рисунке ранги упрощены для наглядности. В журнал запишите полные шестнадцатеричные значения.

![В примере у старого пакета меньше числовой ранг, поэтому выбран он.](/assets/engineering-notes-e-20261214/rockusb-windows-driver-rank-inf-en.webp)

*В примере у старого пакета меньше числовой ранг, поэтому выбран он.*

## Сверьте версию с платой

Запишите поставщика, дату и версию на вкладке «Драйвер», имя INF на вкладке «Сведения» и путь экземпляра. Если нового пакета среди кандидатов нет, проверьте идентификаторы оборудования, архитектуру системы и режим загрузки платы.

Сначала проверьте наличие INF в хранилище, затем соответствие экземпляру и только потом ранг. В первом случае поможет журнал установки, во втором — идентификаторы оборудования. После привязки проверьте обнаружение платы в RKDevTool.

**Означает ли `oem14.inf` один и тот же пакет на двух ПК?**

Этот номер присваивается локально. Между стендами сравнивайте исходное имя INF, поставщика, дату и версию. Сохраните данные исправного стенда для повторной проверки.

## Документация и другие материалы

- [Rockchip Driver Assistant установлен, но RKDevTool не видит плату. Что проверить?](/ru/articles/rockusb-windows-setupapi-log/)
- [DriverAssitant 5.13: драйверы Rockusb и ADB в Windows](/ru/articles/rockchip-tool-driver-assistant/)
- [Microsoft · Driver selection](https://learn.microsoft.com/en-us/windows-hardware/drivers/install/overview-of-the-driver-selection-process)
- [Microsoft · PnPUtil](https://learn.microsoft.com/en-us/windows-hardware/drivers/devtest/pnputil-command-syntax)
