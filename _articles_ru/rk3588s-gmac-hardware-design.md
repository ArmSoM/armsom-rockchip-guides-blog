---
title: "Ethernet RK3588S: GMAC, PHY и направление такта"
description: "Ethernet RK3588S: GMAC, PHY и направление такта. Схемы RK3588S, ограничения PCB и проверка с CM7S и Sige7S."
excerpt: "Ethernet RK3588S: GMAC, PHY и направление такта. Схемы RK3588S, ограничения PCB и проверка с CM7S и Sige7S."
translation_key: "rk3588s-gmac-hardware-design"
slug: "rk3588s-gmac-hardware-design"
lang: "ru"
date: "2026-11-09"
author: "ArmSoM Editorial"
category: "production"
products: ["CM7s", "Sige7s"]
tags: ["RK3588S", "hardware design", "CM7s", "Sige7s"]
image: "/assets/localized/figures/en/fa2416e5c1bf8ddcd498.webp"
---


<!-- rk3588s-hardware-v12-20261109 -->

# Ethernet RK3588S: GMAC, PHY и направление такта

Основа — китайский RK3588S Hardware Design Guide V1.2 (2023-12-14), для проверки схем и PCB. Носители CM7S проектируют по интерфейсам модуля; Sige7S подходит для оценки ПО и периферии. Возможности SoC не равны разъёмам платы. Проверяйте SDK/BSP, ядро, ревизию, прошивку и мультиплексирование. Значения взяты из источника, не из измерений ArmSoM.

**RK3588S Hardware Design Guide V1.2 (2023-12-14), CN** · §2.3.10; §3.4.17

## Один GMAC1 и проверка VCCIO5

RK3588S предоставляет один GMAC1 для внешнего RGMII/RMII PHY. VCCIO5 W26 выбирает 1.8V/3.3V; фиксированное вспомогательное питание 1.8V на W25 сохраняют. Отдельное упоминание ETH0 не означает второй контроллер. Согласуйте направление 50MHz RMII у MAC и PHY, исключая два выхода.

## Проверьте задержку и согласование

TX: место под 0Ω у SoC; RX: 22Ω у PHY; MDIO: 1.5–1.8kΩ вверх. Совместно проверяют задержку PHY, PCB и BSP, избегая двойной компенсации. Тестируют скорости, двунаправленную нагрузку, ошибки и сброс. RGMII нельзя подключать прямо к RJ45.

## Параметры и проверочная таблица

| Параметр | Значение источника |
| --- | --- |
| Импеданс RGMII | 50Ω ±10% несимметрично |
| Разница группы TX/RX и такта | <120mil |
| Длина трассы | <5in |
| Подтяжка MDIO | 1.5–1.8kΩ |

## Исходные рисунки

Соответствующее английское руководство для этой партии не найдено. Все четыре версии используют снимки китайского оригинала с локализованными подписями. Откройте изображение в полном разрешении; текст и таблицы можно копировать. Номера относятся к физическим страницам PDF.

[![Ethernet RK3588S: GMAC, PHY и направление такта · 2-139](/assets/localized/figures/en/fa2416e5c1bf8ddcd498.webp)](/assets/localized/figures/en/fa2416e5c1bf8ddcd498.webp)

Китайский оригинал · PDF 133 · 2-139

[![Ethernet RK3588S: GMAC, PHY и направление такта · 2-140](/assets/localized/figures/en/7dc3ee07d8e3751d65b6.webp)](/assets/localized/figures/en/7dc3ee07d8e3751d65b6.webp)

Китайский оригинал · PDF 135 · 2-140

## Разработка с ArmSoM

CM7S подходит для собственного носителя: сначала определите встроенные питание, DDR и загрузку, затем проектируйте за пределами разъёмов. Sige7S служит базой оценки ПО и периферии. Для обоих изделий проверяйте вывод интерфейсов, контакты, уровни, образы и охлаждение по нужной ревизии. Схема SoC не является схемой подключения изделия.

- [ArmSoM CM7S](https://www.armsom.org/cm7s) · [CM7S Docs](https://docs.armsom.org/armsom-cm7s)
- [ArmSoM Sige7S](https://www.armsom.org/sige7s) · [Sige7S Docs](https://docs.armsom.org/armsom-sige7s)

## Читайте далее

- [RK3588S: 30 тем аппаратного проектирования](/ru/articles/rk3588s-hardware-design-series/)
- [Аудио RK3588S: I2S, PDM и массивы микрофонов](/ru/articles/rk3588s-audio-hardware-design/)
- [GPIO и SARADC RK3588S: домены и кнопки](/ru/articles/rk3588s-gpio-saradc-hardware/)
