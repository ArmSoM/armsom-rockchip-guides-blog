---
title: Linux загрузился, но настройки пусты. Сохранение конфигурации Forge1
description: Если шлюз Forge1 монтирует раздел, а файл настроек пуст, проверьте, не обнуляет ли приложение старый файл при открытии. Восстановление файловой системы не завершает запись приложения.
excerpt: Если шлюз Forge1 монтирует раздел, а файл настроек пуст, проверьте, не обнуляет ли приложение старый файл при открытии. Восстановление файловой системы не завершает запись приложения.
translation_key: linux-atomic-config-fsync-rename-forge1
slug: linux-atomic-config-fsync-rename-forge1
lang: ru
date: '2026-12-14'
author: ArmSoM Editorial
category: storage
products:
- Forge1
tags:
- Forge1
- Linux
- fsync
image: /assets/fae-engineering-20261214/linux-atomic-config-fsync-rename-forge1-en.webp
social_image: /assets/fae-engineering-20261214/linux-atomic-config-fsync-rename-forge1-en.webp
social_image_alt: У записи файла, замены имени и синхронизации каталога разные гарантии.
---

## Отделите ошибку монтирования

На тестовой копии сохраните результаты записи, журнал загрузки и размер файла. Узнайте, где хранится путь — на постоянном носителе, во временной системе или в сбрасываемом слое. При ошибках ввода-вывода сначала сохраните данные.

## Оставьте старый файл до конца записи

Пример Python работает с демонстрационным файлом в текущем каталоге. Один процесс создаёт временный файл рядом с целевым, сбрасывает буфер и синхронизирует дескриптор. Затем атомарно заменяет имя в той же файловой системе и синхронизирует родительский каталог. Только теперь сообщает об успехе.

```python
import json
import os
from pathlib import Path
from tempfile import NamedTemporaryFile

def save_config(target, settings):
    tmp = None
    try:
        with NamedTemporaryFile(
            mode="w", encoding="utf-8", dir=target.parent, delete=False
        ) as f:
            tmp = Path(f.name)
            json.dump(settings, f, ensure_ascii=False, allow_nan=False)
            f.flush()
            os.fsync(f.fileno())
        os.replace(tmp, target)
        tmp = None
        fd = os.open(target.parent, os.O_RDONLY | os.O_DIRECTORY)
        try:
            os.fsync(fd)
        finally:
            os.close(fd)
    finally:
        if tmp is not None:
            tmp.unlink(missing_ok=True)

save_config(Path("demo-settings.json"), {"revision": 2})
```

![У записи файла, замены имени и синхронизации каталога разные гарантии.](/assets/fae-engineering-20261214/linux-atomic-config-fsync-rename-forge1-en.webp)

*У записи файла, замены имени и синхронизации каталога разные гарантии.*

## Проверьте три момента

В тестовом каталоге остановите процесс перед заменой и прочтите старый файл. После замены откройте заново и проверьте версию. Если синхронизация каталога не удалась, имя уже могло измениться, но сохранность не подтверждена. Зарегистрируйте ошибку. Остановка процесса не имитирует отключение питания.

Измените версию с 2 на 3, пока другой процесс держит старый файл открытым. Он может видеть 2, а новое открытие покажет 3. При уведомлении о перезагрузке настроек служба должна заново открыть и проверить файл.

**Можно применить пример к системным настройкам?**

Учтите права временного файла, владельца, метки, конкурирующие записи и открытые дескрипторы. Испытайте отключение питания на восстанавливаемом носителе.

## Документация и другие материалы

- Rockchip 文件系统 FAQ V1.2.0 · RK-PC-YF-025 · с. 4–6, 8–10
- [ArmSoM Forge1](https://www.armsom.org/product-page/forge1) · [Forge1 Документация платы](https://docs.armsom.org/armsom-forge1)
- [Защита Rockchip при внезапном отключении питания: eMMC/UFS, пороги PMIC и сброс](/ru/articles/098-rockchip-power-loss-protection/)
- [fsync(2)](https://manpages.debian.org/trixie/manpages-dev/fsync.2.en.html)
- [rename(2)](https://manpages.debian.org/trixie/manpages-dev/rename.2.en.html)
