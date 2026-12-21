---
title: Почему ping иногда проходит при несовпадении SGMII и 1000BASE-X?
description: Проверьте последовательный участок между MAC и PHY и интерпретацию его служебных данных.
excerpt: Проверьте последовательный участок между MAC и PHY и интерпретацию его служебных данных.
translation_key: sgmii-1000base-x-inband-status
slug: sgmii-1000base-x-inband-status
lang: ru
date: '2026-12-08'
author: ArmSoM Editorial
category: storage
products: []
tags:
- SGMII
- 1000BASE-X
- PCS
image: /assets/engineering-notes-c-20261208/sgmii-1000base-x-inband-status-en.webp
social_image: /assets/engineering-notes-c-20261208/sgmii-1000base-x-inband-status-en.webp
social_image_alt: Одинаковая символьная скорость при разном назначении служебного слова
---

## Обозначьте участок на схеме

Путь может включать MAC в SoC, PCS, внешний PHY и кабель. Выделите внутреннюю последовательную линию. Оба гигабитных режима могут работать на 1,25 Гбод с кодированием 8b/10b. Скорость медного порта 1 Гбит/с не определяет режим внутреннего интерфейса.

## Сравните смысл служебного слова

В SGMII PHY передаёт MAC состояние связи, скорость и дуплекс. У 1000BASE-X поля согласования имеют иное назначение, включая возможности дуплекса и паузы. При несовпадении настроек отдельные пакеты могут проходить, хотя состояние или управление потоком интерпретируются неверно.

```bash
ip -br link
ethtool eth0
ip -s link show dev eth0
```

![Одинаковая символьная скорость при разном назначении служебного слова](/assets/engineering-notes-c-20261208/sgmii-1000base-x-inband-status-en.webp)

## Соберите данные с двух сторон

Запишите модели, режимы, настройки внутриполосного обмена и результат согласования с партнёром. При поддерживаемом переключении линии сравните состояния и счётчики обоих концов. Показания ethtool для одного порта не раскрывают автоматически конфигурацию внутреннего PCS.

Если драйвер поддерживает `ethtool -S eth0`, сохраните счётчики до и после смены состояния линии и сравните приращения. Названия зависят от драйвера. Сначала определите, к какому блоку относится счётчик: MAC, PCS или PHY.

## Источники и дополнительные материалы

- [Linux · PHY Abstraction Layer](https://docs.kernel.org/networking/phy.html)
- [Linux · phylink](https://docs.kernel.org/networking/sfp-phylink.html)
- [Rockchip GMAC: полная настройка RGMII, RMII, SGMII и QSGMII](/ru/articles/065-rockchip-gmac-mode-configuration/)
