---
title: Linux SPI возвращает 0xFF вместо ID. Когда снимается сигнал CS?
description: На Sige7 датчик получает верную команду, но в ответе одни единицы. Чтение постоянного ID поможет проверить границы обмена и момент выборки.
excerpt: На Sige7 датчик получает верную команду, но в ответе одни единицы. Чтение постоянного ID поможет проверить границы обмена и момент выборки.
translation_key: linux-spidev-register-read-cs-gap
slug: linux-spidev-register-read-cs-gap
lang: ru
date: '2026-12-18'
author: ArmSoM Editorial
category: interfaces
products:
- Sige7
- CM5
tags:
- SPI
- spidev
- CS
image: /assets/fae-engineering-20261218/linux-spidev-register-read-cs-gap-en.webp
social_image: /assets/fae-engineering-20261218/linux-spidev-register-read-cs-gap-en.webp
social_image_alt: Сигнал CS остаётся активным при переходе от команды к ответу.
---

## Нарисуйте обмен по паспорту датчика

Допустим, CS активен при низком уровне, за байтом команды сразу идёт байт ответа без холостых тактов. Запишите CS, SCLK, MOSI и MISO с запуском по спаду CS. Все 16 тактов должны попасть в один низкий интервал. Сверьте код команды, режим и число холостых тактов с паспортом.

## Объедините две передачи

В Linux spidev между отдельными вызовами `write()` и `read()` снимает CS. Некоторые датчики при этом сбрасывают команду. Функция рассчитана на открытый дескриптор с заданными частотой, режимом и длиной слова 8 бит. В `SPI_IOC_MESSAGE(2)` обе передачи идут с нулевым `cs_change`.

```c
#include <linux/spi/spidev.h>
#include <stdint.h>
#include <sys/ioctl.h>

int read_id(int fd, uint8_t cmd, uint8_t *id)
{
    struct spi_ioc_transfer x[2] = {0};
    x[0].tx_buf = (uintptr_t)&cmd;
    x[0].len = 1;
    x[1].rx_buf = (uintptr_t)id;
    x[1].len = 1;
    int n = ioctl(fd, SPI_IOC_MESSAGE(2), x);
    return n == 2 ? 0 : -1;
}
```

![Сигнал CS остаётся активным при переходе от команды к ответу.](/assets/fae-engineering-20261218/linux-spidev-register-read-cs-gap-en.webp)

*Сигнал CS остаётся активным при переходе от команды к ответу.*

## Сравните восьмой и девятый такты

Повторите захват на той же частоте. Если импульс CS исчез и ID верен, сохраните запись для повторных проверок. Если MISO остаётся высоким, проверьте питание, выбор микросхемы и бит чтения. Если помогает снижение частоты, оцените запас времени для выборки.

Если нужны восемь холостых тактов, вставьте передачу байта заполнения по паспорту и используйте `SPI_IOC_MESSAGE(3)`. При активном CS ожидайте 24 такта и проверяйте возврат трёх байтов.

**Возврат двух байтов подтверждает ID?**

Это лишь длина обмена. Сравните фиксированные биты с паспортом, исключив по маске изменяемые биты ревизии.

## Документация и другие материалы

- Rockchip · Linux SPI V3.8.0 · RK-KF-YF-020 · с. 6, 9–10, 18
- [ArmSoM Sige7](https://www.armsom.org/sige7) · [Sige7 Документация платы](https://docs.armsom.org/armsom-sige7)
- [ArmSoM CM5](https://www.armsom.org/cm5) · [CM5 Документация платы](https://docs.armsom.org/armsom-cm5)
- [Rockchip Linux SPI: master/slave, драйверы и производительность](/ru/articles/144-rockchip-linux-spi/)
- [Linux · SPI userspace API](https://docs.kernel.org/spi/spidev.html)
