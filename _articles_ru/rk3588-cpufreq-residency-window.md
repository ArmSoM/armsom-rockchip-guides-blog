---
title: RK3588 достиг высокой частоты. Как узнать, сколько времени он на ней работал?
description: Снимите статистику CPUFreq до и после задачи и вычислите долю времени на каждой частоте.
excerpt: Снимите статистику CPUFreq до и после задачи и вычислите долю времени на каждой частоте.
translation_key: rk3588-cpufreq-residency-window
slug: rk3588-cpufreq-residency-window
lang: ru
date: '2026-12-08'
last_modified_at: '2026-12-10'
author: ArmSoM Editorial
category: power
products:
- Sige7
tags:
- RK3588
- CPUFreq
- Linux
image: /assets/engineering-notes-d-20261208/rk3588-cpufreq-residency-window-en.webp
social_image: /assets/engineering-notes-d-20261208/rk3588-cpufreq-residency-window-en.webp
social_image_alt: Соотношение времени 1 к 4 даёт средневзвешенные 1,56 ГГц.
---

## Найдите нужную политику

На плате RK3588, например Sige7, проверьте related_cpus в каталогах политик. Запишите, какие ядра делят управление частотой, где выполнялась задача, какой выбран регулятор и какие заданы пределы. Одно чтение scaling_cur_freq характеризует только отдельный момент.

## Вычтите счётчики

Если доступен time_in_state, сохраните таблицу до и после нагрузки. Сопоставляйте строки по частоте. Пусть счётчик для 600 МГц вырос на 200, а для 1,8 ГГц на 800. При двух состояниях доли равны 20% и 80%, средневзвешенная частота — 1,56 ГГц. Единица счётчика в отношении сокращается.

![Соотношение времени 1 к 4 даёт средневзвешенные 1,56 ГГц.](/assets/engineering-notes-d-20261208/rk3588-cpufreq-residency-window-en.webp)

*Соотношение времени 1 к 4 даёт средневзвешенные 1,56 ГГц.*

```bash
for p in /sys/devices/system/cpu/cpufreq/policy*; do
  printf '%s: ' "$p"
  cat "$p/related_cpus"
done
cat /sys/devices/system/cpu/cpufreq/policy0/stats/time_in_state
```

## Уточните границы вывода

Включите в знаменатель все частоты. Сравнивайте одну политику в пределах одной загрузки. Статистика охватывает и простой. Для оценки задачи отдельно сохраните время выполнения, температуру и сведения о миграции потоков. Если каталог stats отсутствует, историю прошедшего запуска таким способом не восстановить.

Если сумма разностей равна нулю, распределение за интервал вычислить нельзя. Несколько CPU могут ссылаться на статистику одной политики; в сводке учитывайте её один раз.

**На двух ядрах одинаковые приращения. Надо ли складывать их?**

Проверьте, относятся ли ядра к одной policy. Если счётчики общие, а на одной частоте добавилось 40 тактов из 100 по этой policy, её доля за интервал равна 40%. Запишите одну строку для policy и перечислите входящие в неё ядра.

## Источники и дополнительные материалы

- [Linux · CPUFreq statistics](https://docs.kernel.org/cpu-freq/cpufreq-stats.html)
- [Linux · CPU performance scaling](https://docs.kernel.org/admin-guide/pm/cpufreq.html)
- [ArmSoM · Sige7](https://docs.armsom.org/armsom-sige7)
- [Полное руководство Rockchip CPUFreq: CPU DVFS, OPP, PVTM и диагностика](/ru/articles/057-rockchip-cpufreq/)
