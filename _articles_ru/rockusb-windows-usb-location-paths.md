---
title: Две платы Rockchip в Windows называются одинаково. Как различить USB-порты?
description: Составьте карту портов на стенде с одной платой, затем подключите второе устройство RockUSB.
excerpt: Составьте карту портов на стенде с одной платой, затем подключите второе устройство RockUSB.
translation_key: rockusb-windows-usb-location-paths
slug: rockusb-windows-usb-location-paths
lang: ru
date: '2026-12-08'
last_modified_at: '2026-12-10'
author: ArmSoM Editorial
category: interfaces
products: []
tags:
- RockUSB
- Windows
- USB
image: /assets/engineering-notes-d-20261208/rockusb-windows-usb-location-paths-en.webp
social_image: /assets/engineering-notes-d-20261208/rockusb-windows-usb-location-paths-en.webp
social_image_alt: Два разъёма одного компьютера с условными окончаниями путей USB(1) и USB(2).
---

## Начните с одного разъёма

В одном режиме загрузки обе платы могут использовать один драйвер и отображаться под одним именем. Подключите только плату на позиции A. В свойствах устройства откройте «Сведения» и запишите путь к экземпляру устройства и пути расположения. Первый идентифицирует экземпляр, второй описывает его место в дереве устройств компьютера.

## Переставьте ту же плату

Когда запись не выполняется, переместите плату из A в B и повторите чтение. Окончания USB(1) и USB(2) на рисунке условны. На стенде сохраняйте полные пути. Верните вторую плату в A и сопоставьте оба активных экземпляра с разъёмами.

![Два разъёма одного компьютера с условными окончаниями путей USB(1) и USB(2).](/assets/engineering-notes-d-20261208/rockusb-windows-usb-location-paths-en.webp)

*Два разъёма одного компьютера с условными окончаниями путей USB(1) и USB(2).*

```powershell
Get-PnpDevice -PresentOnly | Where-Object { $_.InstanceId -like 'USB*' } |
    Select-Object FriendlyName, InstanceId
$id = Read-Host 'InstanceId'
(Get-PnpDeviceProperty -InstanceId $id -KeyName 'DEVPKEY_Device_LocationPaths').Data
```

## Что занести в журнал

Запишите компьютер, концентратор, разъём, текущий экземпляр и маркировку платы. После замены док-станции проверьте карту снова. Смена режима может вызвать повторное перечисление устройств. Если утилита показывает только номера целей, проверьте соответствие с одной подключённой платой.

Попросите коллегу определить A только по таблице. Отключите плату без активной операции и проверьте, какая запись исчезла. При расхождении убедитесь, что ранее выбрали тот же функциональный узел составного USB-устройства.

**Что должно измениться, если поменять две платы местами?**

Остановите загрузку и поменяйте местами платы с метками A и B. Если полный путь остаётся за разъёмом, а метка перемещается вместе с платой, выбирайте стенд по пути и записывайте номер платы по метке. После замены концентратора повторите проверку.

## Источники и дополнительные материалы

- [Microsoft · DEVPKEY_Device_LocationPaths](https://learn.microsoft.com/en-us/windows-hardware/drivers/install/devpkey-device-locationpaths)
- [Microsoft · Get-PnpDeviceProperty](https://learn.microsoft.com/en-us/powershell/module/pnpdevice/get-pnpdeviceproperty?view=windowsserver2025-ps)
- [Rockchip Driver Assistant установлен, но RKDevTool не видит плату. Что проверить?](/ru/articles/rockusb-windows-setupapi-log/)
