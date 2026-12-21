---
title: Пропадало ли питание SSD на Sige7? Сравниваем два снимка NVMe SMART
description: Проверяем отключения NAS по серийному номеру и изменению счётчиков.
excerpt: Проверяем отключения NAS по серийному номеру и изменению счётчиков.
translation_key: sige7-nvme-smart-counter-deltas
slug: sige7-nvme-smart-counter-deltas
lang: ru
date: '2026-12-08'
author: ArmSoM Editorial
category: linux
products:
- Sige7
tags:
- Sige7
- NVMe
- SMART
image: /assets/engineering-notes-20261208/sige7-nvme-smart-counter-deltas.webp
social_image: /assets/engineering-notes-20261208/sige7-nvme-smart-counter-deltas-share.webp
social_image_alt: Пример изменения счётчиков между двумя снимками SMART одного контроллера
---

Значение 17 могло накопиться ещё в другом компьютере. Чтобы проверить интересующий период, сохраните состояние перед началом наблюдения и после него.

## Убедитесь, что это тот же контроллер

Команда nvme list покажет модель и серийный номер. Вместе со SMART сохраните время, версию прошивки и схему питания. После перезагрузки имя устройства может измениться. Сопоставляйте снимки по серийному номеру и сохраняйте исходный JSON с единицами температуры.

```bash
nvme list
date -Is
sudo nvme smart-log /dev/nvme0 -o json > smart-before.json
# t1
nvme list
date -Is
sudo nvme smart-log /dev/nvme0 -o json > smart-after.json
jq '{unsafe_shutdowns,media_errors,num_err_log_entries}' smart-{before,after}.json
```

![Пример изменения счётчиков между двумя снимками SMART одного контроллера](/assets/engineering-notes-20261208/sige7-nvme-smart-counter-deltas.webp)

## Посчитайте разницу

Если unsafe_shutdowns вырос с 17 до 18, а media_errors остался нулевым, диск отметил ещё одно нештатное выключение без роста ошибок носителя. Эти данные сами по себе не определяют причину сбоя или целостность файловой системы.

Выполните чтения before и after в разное время, сверяя путь контроллера. Снимок внешнего тестового диска и снимок внутреннего SSD сравнивать по разнице нельзя, даже если набор полей JSON совпадает.

## Сопоставьте с журналом ядра

Проверьте перезагрузки и тайм-ауты NVMe между снимками. В журнал ошибок могут попадать и ошибки команд. Файлы проверьте по известным контрольным суммам. После штатного выключения и запуска сохраните новую точку отсчёта.

![Портативный NAS на Sige7 из проекта ArmSoMNAS](/assets/armsomnas-case/compact-desktop.webp)

## Технические источники и материалы

- [ArmSoM Docs · Sige7](https://docs.armsom.org/armsom-sige7)
- [nvme-cli · nvme-smart-log](https://github.com/linux-nvme/nvme-cli/blob/master/Documentation/nvme-smart-log.txt)
- [libnvme · SMART / Health Information](https://github.com/linux-nvme/libnvme/blob/master/doc/rst/types.rst)
- [ArmSoM Sige7: открытые тесты и практические проекты на RK3588](/ru/articles/armsom-sige7-community-linux-projects/)
