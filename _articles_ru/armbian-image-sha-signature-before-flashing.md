---
title: Как проверить образ Armbian перед записью на карту для ArmSoM
description: Сверьте контрольную сумму сжатого образа и проверьте подпись издателя до запуска программы записи.
excerpt: Сверьте контрольную сумму сжатого образа и проверьте подпись издателя до запуска программы записи.
translation_key: armbian-image-sha-signature-before-flashing
slug: armbian-image-sha-signature-before-flashing
lang: ru
date: '2026-12-08'
author: ArmSoM Editorial
category: linux
products: []
tags:
- Armbian
- SHA-256
- OpenPGP
image: /assets/engineering-notes-c-20261208/armbian-image-sha-signature-before-flashing-en.webp
social_image: /assets/engineering-notes-c-20261208/armbian-image-sha-signature-before-flashing-en.webp
social_image_alt: Проверка одного сжатого образа по контрольной сумме и отдельной подписи
---

## Найдите нужный файл

На странице Armbian выберите модель платы, ветку ядра и выпуск. Положите .img.xz, .sha и .asc из одного выпуска в один каталог. Если в списке указан сжатый образ, считайте хеш именно для него. После распаковки байты и контрольная сумма изменятся.

## Проверьте сумму и подпись

Подставьте имя файла в пример для Linux. Утилита проверяет имя из списка, а GnuPG проверяет подпись открытым ключом. Сверьте полный отпечаток ключа с официальными указаниями Armbian. Контрольная сумма с неизвестного зеркала сама по себе не подтверждает издателя.

```bash
image='Armbian_EXAMPLE.img.xz'
sha256sum -c "$image.sha"
gpg --verify "$image.asc" "$image"
```

![Проверка одного сжатого образа по контрольной сумме и отдельной подписи](/assets/engineering-notes-c-20261208/armbian-image-sha-signature-before-flashing-en.webp)

## Разберите расхождение

При сообщении об отсутствующем файле проверьте каталог, имя и выпуск. Если имя совпало, а сумма отличается, загрузите выпуск заново. Сохраните имя, сумму, отпечаток и дату. Проверка записанной карты относится уже к носителю.

Если хеш совпал, но GnuPG вывел `No public key`, издатель пока не подтверждён. Получите ключ из источника, указанного в документации, сверьте отпечаток и повторите проверку того же сжатого образа.

## Источники и дополнительные материалы

- [Armbian · Choosing an image](https://docs.armbian.com/getting-started/choosing-an-image/)
- [GnuPG · Verifying signatures](https://gnupg.org/documentation/manuals/gnupg24/gpg.1.html)
- [ArmSoM × Armbian: от выбора образа до первого проекта на Linux](/ru/articles/armsom-armbian-getting-started/)
