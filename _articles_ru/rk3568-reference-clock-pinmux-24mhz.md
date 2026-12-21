---
title: RK3568 показывает 24 МГц, но на выводе нет сигнала. Где пропала частота?
description: На плате семейства RK3568, например Sige3, заданная частота, назначение вывода и сигнал у нагрузки проверяются отдельно.
excerpt: На плате семейства RK3568, например Sige3, заданная частота, назначение вывода и сигнал у нагрузки проверяются отдельно.
translation_key: rk3568-reference-clock-pinmux-24mhz
slug: rk3568-reference-clock-pinmux-24mhz
lang: ru
date: '2026-12-18'
author: ArmSoM Editorial
category: interfaces
products:
- Sige3
tags:
- RK3568
- CLK_WIFI
- Pinmux
image: /assets/fae-engineering-20261218/rk3568-reference-clock-pinmux-24mhz-en.webp
social_image: /assets/fae-engineering-20261218/rk3568-reference-clock-pinmux-24mhz-en.webp
social_image_alt: Проверяйте путь от источника через мультиплексор до входа периферии.
---

## Проследите вход тактирования

От входа периферии пройдите по схеме до контакта SoC через промежуточные элементы. В примере для RK3568 используется `CLK_WIFI` от PMUCRU. Убедитесь, что сигнал разведён на вашей плате и вывод свободен от конфликтов. Выдать тактовый сигнал может не любой GPIO.

## Сравните простой и работу

При наличии доступа к `debugfs` сохраните данные в двух режимах. Проверьте источник, частоту и счётчик включений в `clk_summary`. Найдите владельца вывода в `pinmux-pins`. Если поиск пуст, просмотрите полные списки с именами и номерами из вашего BSP.

```bash
cd /sys/kernel/debug || exit 1
grep -iE 'wifi|clkout|cifout' clk/clk_summary
grep -iE 'wifi|clkout|cifout' pinctrl/*/pinmux-pins
```

![Проверяйте путь от источника через мультиплексор до входа периферии.](/assets/fae-engineering-20261218/rk3568-reference-clock-pinmux-24mhz-en.webp)

*Проверяйте путь от источника через мультиплексор до входа периферии.*

## Измерьте период

Частоте 24 МГц соответствует около 41,67 нс. Используйте малонагружающий щуп с короткой землёй на контрольной точке и у входа. Если сигнал есть только у источника, проверьте последовательные резисторы, разрешение буфера и пайку. Если пропадает в простое, изучите управление питанием.

При сбое только на старте запускайте захват по снятию сброса. Сопоставьте момент появления стабильного такта с требованиями периферии. После загрузки этот дефект можно не заметить.

**Достаточно `assigned-clock-rates` для постоянного сигнала?**

Свойство задаёт частоту. Выясните, кто включает тактирование, кто назначает вывод и когда периферии нужен непрерывный сигнал.

## Документация и другие материалы

- Rockchip · GPIO Output Clocks V1.1.0 · RK-KF-YF-174 · с. 17–18
- [ArmSoM Sige3](https://www.armsom.org/sige3) · [Sige3 Документация платы](https://docs.armsom.org/armsom-sige3)
- [Вывод тактовой частоты на GPIO Rockchip: mapping, DTS и тестирование](/ru/articles/034-rockchip-gpio-output-clocks/)
- [Linux · Common Clock Framework](https://docs.kernel.org/driver-api/clk.html)
- [Linux · pinctrl](https://www.kernel.org/doc/html/latest/driver-api/pin-control.html)
