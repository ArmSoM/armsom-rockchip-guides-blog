---
title: Какой порт передаёт данные? Проверка Rockchip GMAC с iperf3
description: На Sige5 или Sige7 с двумя портами сначала проверьте маршрут. Оставьте плату клиентом iperf3 и между двумя запусками меняйте только флаг направления.
excerpt: На Sige5 или Sige7 с двумя портами сначала проверьте маршрут. Оставьте плату клиентом iperf3 и между двумя запусками меняйте только флаг направления.
translation_key: rockchip-gmac-iperf3-tx-rx-signal-quality
slug: rockchip-gmac-iperf3-tx-rx-signal-quality
lang: ru
date: '2026-12-14'
author: ArmSoM Editorial
category: interfaces
products:
- Sige5
- Sige7
tags:
- GMAC
- iperf3
- RGMII
image: /assets/fae-engineering-20261214/rockchip-gmac-iperf3-tx-rx-signal-quality-en.webp
social_image: /assets/fae-engineering-20261214/rockchip-gmac-iperf3-tx-rx-signal-quality-en.webp
social_image_alt: Стрелки показывают направление полезных данных. Сигнал проверяют отдельно.
---

## От кабеля до контроллера

Подключайте один порт за раз. Сохраните второй узел, кабель и путь через коммутатор. Проверьте маршрут, интерфейс, скорость и драйвер. Замените пример адреса и `eth0`. По схеме отличите GMAC с внешним PHY по RGMII от отдельного сетевого контроллера. Точки измерений различаются.

```bash
ip route get 192.0.2.10
ethtool -i eth0
ethtool eth0
ip -s link show dev eth0
```

## Кто передаёт данные

Запустите сервер на ПК. Обычно плате отведена передача, с `-R` она принимает данные. Снимите прирост счётчиков пакетов, ошибок и потерь на обоих концах за каждый запуск. Подтверждения TCP идут обратно, поэтому меняются оба счётчика байтов.

**PC**

```bash
iperf3 -s
```

**ArmSoM**

```bash
ip -s link show dev eth0
iperf3 -c 192.0.2.10 -i 1 -t 30
ip -s link show dev eth0
iperf3 -c 192.0.2.10 -i 1 -t 30 -R
ip -s link show dev eth0
```

![Стрелки показывают направление полезных данных. Сигнал проверяют отдельно.](/assets/fae-engineering-20261214/rockchip-gmac-iperf3-tx-rx-signal-quality-en.webp)

*Стрелки показывают направление полезных данных. Сигнал проверяют отдельно.*

## Следующее измерение

Если замедлена лишь передача платы, замените кабель проверенным, оцените загрузку ЦП, очереди и приём на ПК. Для RGMII сигналы TXC/TXD идут к PHY, RXC/RXD обратно. Подтвердите воспроизводимость перед электрическими испытаниями.

Если оба теста идут через eth1, нулевые потери на `eth0` ничего не говорят о проверяемом порте. В выводе маршрута проверьте интерфейс dev и локальный адрес src.

**Хорошая скорость подтверждает качество сигнала?**

Она характеризует конкретную нагрузку. Для проверки сигнала нужны заданная скорость, режим PHY, оснастка и протокол измерений.

## Документация и другие материалы

- Rockchip Developer Guide GMAC Ethernet SQ Test V1.0.0 · RK-KF-YF-130 · с. 4–5, 9–12
- [ArmSoM Sige5](https://www.armsom.org/sige5) · [Sige5 Документация платы](https://docs.armsom.org/armsom-sige5)
- [ArmSoM Sige7](https://www.armsom.org/sige7) · [Sige7 Документация платы](https://docs.armsom.org/armsom-sige7)
- [Rockchip Linux GMAC: полное руководство по PHY, MAC-адресам, PTP и отладке TX/RX](/ru/articles/063-rockchip-linux-gmac/)
- [ESnet · iperf3](https://software.es.net/iperf/invoking.html)
