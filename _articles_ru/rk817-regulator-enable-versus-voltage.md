---
title: RK817 показывает 1,8 В, а на периферии ноль. Где измерять?
description: Разделите уставку Linux, состояние включения и напряжение непосредственно на нагрузке.
excerpt: Разделите уставку Linux, состояние включения и напряжение непосредственно на нагрузке.
translation_key: rk817-regulator-enable-versus-voltage
slug: rk817-regulator-enable-versus-voltage
lang: ru
date: '2026-12-08'
author: ArmSoM Editorial
category: power
products: []
tags:
- RK817
- PMIC
- regulator
image: /assets/engineering-notes-c-20261208/rk817-regulator-enable-versus-voltage-en.webp
social_image: /assets/engineering-notes-c-20261208/rk817-regulator-enable-versus-voltage-en.webp
social_image_alt: Уставка, напряжение на выходе и на нагрузке дают разные сведения
---

## Найдите одну и ту же цепь

Пройдите по схеме от входа питания устройства через ключ до выхода RK817. Сверьте ссылку supply в дереве для этой ревизии. Номер regulator.N может измениться, поэтому используйте имена и связи.

## Прочитайте настройку и состояние

regulator_get_voltage может вернуть настроенное напряжение при выключенном выходе. Если доступны статус или regulator_summary в debugfs, зафиксируйте время, счётчик пользователей и состояние периферии. Общая линия может остаться включённой после освобождения одним драйвером.

```bash
for rail in /sys/class/regulator/regulator.*; do
  [ -r "$rail/name" ] || continue
  printf '%s: ' "$rail"
  cat "$rail/name"
done
# debugfs
cat /sys/kernel/debug/regulator/regulator_summary
```

![Уставка, напряжение на выходе и на нагрузке дают разные сведения](/assets/engineering-notes-c-20261208/rk817-regulator-enable-versus-voltage-en.webp)

## Измерьте по обе стороны ключа

В одном и том же режиме измерьте выход регулятора и вход питания компонента. При уставке 1,8 В, измеренных 1,8 В на выходе и нуле на нагрузке проверьте ключ, перемычку и проводящую цепь. Для краткого провала при старте используйте запуск осциллографа по событию.

Запишите отдельно сон и пробуждение: уставку, запрос включения, напряжения на выходе и нагрузке. Если сбой возникает только при пробуждении, совместите осциллограммы по одному событию и посмотрите, где питание исчезает первым.

## Источники и дополнительные материалы

- [Linux · Regulator Consumer Driver Interface](https://docs.kernel.org/power/regulator/consumer.html)
- [Linux · Regulator API](https://docs.kernel.org/driver-api/regulator.html)
- [Полное руководство Rockchip RK817 PMIC: выводы, питание, DTS и отладка](/ru/articles/123-rockchip-rk817-pmic/)
