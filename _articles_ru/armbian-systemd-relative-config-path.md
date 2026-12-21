---
title: Почему в Armbian программа видит настройки из терминала, а при загрузке через systemd — нет?
description: Если на ArmSoM CM5 камера работает при ручном запуске, а системная служба выдаёт ENOENT, проверьте рабочий каталог процесса.
excerpt: Если на ArmSoM CM5 камера работает при ручном запуске, а системная служба выдаёт ENOENT, проверьте рабочий каталог процесса.
translation_key: armbian-systemd-relative-config-path
slug: armbian-systemd-relative-config-path
lang: ru
date: '2026-12-14'
author: ArmSoM Editorial
category: linux
products:
- CM5
tags:
- Armbian
- systemd
- CM5
image: /assets/engineering-notes-e-20261214/armbian-systemd-relative-config-path-en.webp
social_image: /assets/engineering-notes-e-20261214/armbian-systemd-relative-config-path-en.webp
social_image_alt: Один относительный путь указывает на разные файлы в зависимости от рабочего каталога.
---

## Повторите успешный запуск

Допустим, вы перешли в `/opt/vision` и запустили программу. Тогда `config/cam.ini` читается из `/opt/vision/config/cam.ini`. Абсолютный путь к исполняемому файлу в юните определяет только местонахождение самой программы.

## Проверьте действующие параметры

Замените `vision.service` именем своей службы. Изучите основной юнит и дополнения. При стандартном корне без настройки рабочего каталога системная служба стартует из / и ищет `/config/cam.ini`. Последняя команда проверяет каталог работающего процесса.

![Один относительный путь указывает на разные файлы в зависимости от рабочего каталога.](/assets/engineering-notes-e-20261214/armbian-systemd-relative-config-path-en.webp)

*Один относительный путь указывает на разные файлы в зависимости от рабочего каталога.*

```bash
systemctl cat vision.service
systemctl show vision.service -p User -p WorkingDirectory -p ExecStart
journalctl -b -u vision.service -n 20 --no-pager
pid=$(systemctl show -p MainPID --value vision.service)
if [ "$pid" -gt 0 ]; then
    readlink "/proc/$pid/cwd"
fi
```

После выхода процесса MainPID обычно равен нулю, и последняя проверка пропускается. Сохраните точное имя файла из журнала загрузки. Если программа сама меняет каталог, cwd отражает состояние на момент проверки.

## Измените одно условие

Передайте программе полный путь к файлу. Если она использует много относительных путей, задайте `WorkingDirectory=/opt/vision` в разделе `[Service]`. Перечитайте конфигурацию systemd, перезапустите службу на стенде и повторите холодный запуск.

```ini
[Service]
WorkingDirectory=/opt/vision
```

**А если каталог верный?**

Проверьте доступ пользователя службы ко всем родительским каталогам и готовность точки монтирования. При `EACCES` отдельно проверьте права.

## Документация и другие материалы

- [ArmSoM CM5 · Страница продукта](https://www.armsom.org/cm5) · [Документация платы](https://docs.armsom.org/armsom-cm5)
- [Что делать, если USB-устройство появляется после запуска службы сбора данных](/ru/articles/pi-systemd-usb-arrival/)
- [systemd · WorkingDirectory](https://manpages.debian.org/trixie/systemd/systemd.exec.5.en.html)
- [Linux · proc_pid_cwd](https://manpages.debian.org/trixie/manpages/proc_pid_cwd.5.en.html)
