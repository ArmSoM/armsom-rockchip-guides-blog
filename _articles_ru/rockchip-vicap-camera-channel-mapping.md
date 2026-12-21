---
title: Камеры меняются местами после перезапуска. Как связать каналы VICAP с разъёмами?
description: Если передний и задний виды поменялись, пометьте камеры. Проследите каждое изображение до окна приложения.
excerpt: Если передний и задний виды поменялись, пометьте камеры. Проследите каждое изображение до окна приложения.
translation_key: rockchip-vicap-camera-channel-mapping
slug: rockchip-vicap-camera-channel-mapping
lang: ru
date: '2026-12-18'
author: ArmSoM Editorial
category: camera
products:
- AIM7
tags:
- VICAP
- V4L2
- Camera
image: /assets/fae-engineering-20261218/rockchip-vicap-camera-channel-mapping-en.webp
social_image: /assets/fae-engineering-20261218/rockchip-vicap-camera-channel-mapping-en.webp
social_image_alt: Имя узла может измениться при загрузке. Метка позволяет опознать камеру.
---

## Начните с видимой метки

Поставьте перед объективами карточки A, B, C, D. Поочерёдно закройте каждый объектив. Запишите разъём, выходную площадку моста, виртуальный канал VC, объект VICAP, видеоузел и окно. В руководстве описан многоканальный мост. Для отдельных сенсоров на плате-носителе AIM7 используйте реальный граф.

## Пройдите по активным связям

На отладочной системе с доступом к v4l-utils выведите графы устройств. От сенсора или моста дойдите до узла захвата. Подставьте его вместо `/dev/video3`, проверьте формат и размер, затем найдите букву в кадре. Номер узла зависит от порядка обнаружения.

```bash
v4l2-ctl --list-devices
for graph in /dev/media*; do
    [ -e "$graph" ] && media-ctl -d "$graph" -p
done
v4l2-ctl -d /dev/video3 --all
v4l2-ctl -d /dev/video3 --list-formats-ext
```

![Имя узла может измениться при загрузке. Метка позволяет опознать камеру.](/assets/fae-engineering-20261218/rockchip-vicap-camera-channel-mapping-en.webp)

*Имя узла может измениться при загрузке. Метка позволяет опознать камеру.*

## Сравните два холодных запуска

Если меняется лишь номер, определяйте узел при запуске по проверенной топологии. Если исходные кадры верны, а окна Android перепутаны, проверьте привязку Camera ID. Сохраните обе таблицы с ревизией платы.

Пример записи для входа A через VC0 и CIF 0. Сначала виден `/dev/video3`, затем `/dev/video7`. Если в обеих записях видна A, изменилось имя устройства.

**Что делать, если кадров нет?**

Сохраните формат источника и кабель. Проверьте формат соединения, частоту кадров и тактирование. Если сбой появляется только при одновременном захвате, проверьте пропускную способность и синхронизацию моста.

## Документация и другие материалы

- Rockchip · Multi Channel Camera V1.2.0 · RK-KF-YF-296 · с. 5, 16–19, 21–22
- [ArmSoM AIM7](https://www.armsom.org/aim7) · [AIM7 Документация платы](https://docs.armsom.org/armsom-aim7)
- [Четыре камеры на ArmSoM AIM7: прототип машинного зрения на RK3588](/ru/articles/armsom-aim7-four-camera-preview/)
- [Linux · V4L2 device names](https://docs.kernel.org/userspace-api/media/v4l/open.html)
