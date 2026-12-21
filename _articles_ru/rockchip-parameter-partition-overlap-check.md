---
title: Расширение раздела Rockchip. Как найти перекрытие в 2 МиБ в parameter.txt
description: Для образа CM5 требуется увеличить boot с 4 до 6 МиБ. До упаковки рассчитайте, куда попадут дополнительные данные.
excerpt: Для образа CM5 требуется увеличить boot с 4 до 6 МиБ. До упаковки рассчитайте, куда попадут дополнительные данные.
translation_key: rockchip-parameter-partition-overlap-check
slug: rockchip-parameter-partition-overlap-check
lang: ru
date: '2026-12-18'
author: ArmSoM Editorial
category: storage
products:
- CM5
tags:
- GPT
- parameter.txt
- eMMC
image: /assets/fae-engineering-20261218/rockchip-parameter-partition-overlap-check-en.webp
social_image: /assets/fae-engineering-20261218/rockchip-parameter-partition-overlap-check-en.webp
social_image_alt: Новая граница заходит на 2 МиБ в соседний раздел с отметки 20 МиБ.
---

## Прочитайте обе части записи

В примере 0x2000@0x8000(boot) сначала указана длина, а после @ идёт начало. В этом формате сектор равен 512 байтам. Раздел начинается с 16 МиБ и заканчивается перед отметкой 20 МиБ. Допустим, следующий раздел начинается с 0xA000 и продолжается дальше новой границы.

## Считайте до первого свободного сектора

При длине 0x3000 секторов правая граница равна 0xB000 и в раздел не входит. Последний занятый сектор имеет номер 0xAFFF. Перекрытие от 0xA000 до 0xAFFF составляет 4096 секторов. Расчёт не записывает данные на носитель.

```python
size, start, next_start = 0x3000, 0x8000, 0xA000
end = start + size
overlap = max(0, end - next_start)
print(hex(end), overlap * 512 // (1024**2))
# 0xb000 2
```

![Новая граница заходит на 2 МиБ в соседний раздел с отметки 20 МиБ.](/assets/fae-engineering-20261218/rockchip-parameter-partition-overlap-check-en.webp)

*Новая граница заходит на 2 МиБ в соседний раздел с отметки 20 МиБ.*

## Проверьте итоговый образ

Сверьте имена, начала и размеры разделов в GPT. На плате используйте `lsblk -b -o NAME,START,SIZE,PARTLABEL`, уточнив единицы столбцов. Проверьте последующие смещения, выравнивание, ёмкость и процедуру обновления. Сохраните копию данных и образ восстановления.

Для проверки подставьте в расчёт `next_start` равным 0xB000. Перекрытие должно исчезнуть. Отдельно проверьте перенос данных и свободное место в конце диска.

**Все адреса умножать на 512?**

Только поля в таких секторах. Старые схемы могут добавлять смещение, а другие программы выводят байты. Не используйте адреса примера для прошивки.

## Документация и другие материалы

- Rockchip · Partition Layout V1.5.1 · RK-SM-YF-015 · с. 7–8
- [ArmSoM CM5](https://www.armsom.org/cm5) · [CM5 Документация платы](https://docs.armsom.org/armsom-cm5)
- [Разделы Rockchip: полное описание Parameter, GPT, CMDLINE и адресов прошивки](/ru/articles/146-rockchip-partition/)
- [Linux · lsblk(8)](https://man7.org/linux/man-pages/man8/lsblk.8.html)
