---
title: Звук в наушниках есть, но Linux пишет со встроенного микрофона
description: Воспроизведение и запись переключаются независимо. Возьмите исправную гарнитуру и проверьте разъём, доступные входы и поток приложения.
excerpt: Воспроизведение и запись переключаются независимо. Возьмите исправную гарнитуру и проверьте разъём, доступные входы и поток приложения.
translation_key: pulseaudio-headset-mic-source-routing
slug: pulseaudio-headset-mic-source-routing
lang: ru
date: '2026-12-15'
author: ArmSoM Editorial
category: media
products:
- Sige7
tags:
- PulseAudio
- ALSA
- ES8388
image: /assets/fae-engineering-20261215/pulseaudio-headset-mic-source-routing-en.webp
social_image: /assets/fae-engineering-20261215/pulseaudio-headset-mic-source-routing-en.webp
social_image_alt: Проследите событие разъёма до входа и потока приложения.
---

## Сравните состояния разъёма

Уточните наличие микрофонного контакта и распайку. Найдите аналоговый кодек в списке звуковых карт и подставьте его номер вместо 0. Снимите показания до и после подключения. В примере ES8388 отдельно видны Headphone Jack и Headset Mic Jack. Названия у других драйверов отличаются.

## Найдите активную запись

Оставьте запись включённой. Проверьте имя сервера в `pactl info`. Сопоставьте второй столбец краткого списка `source-outputs` с номером в sources. Окончание `.monitor` обычно означает захват воспроизводимого звука.

```bash
cat /proc/asound/cards
amixer -c 0 contents | grep -i -A 3 jack
pactl info
pactl list short sources
pactl list short source-outputs
pactl list sources
```

![Проследите событие разъёма до входа и потока приложения.](/assets/fae-engineering-20261215/pulseaudio-headset-mic-source-routing-en.webp)

*Проследите событие разъёма до входа и потока приложения.*

## Где пропало переключение?

Если определились только наушники, проверьте контакты и возможности драйвера. Оба состояния меняются, но нет входа? Изучите профиль карты и маршруты UCM. Для PipeWire проверьте также правила менеджера сеанса.

На платах вроде Sige7 оба микрофона карты могут использовать один источник. При неизменном номере проверьте Active Port в pactl list sources.

**Почему смена входа по умолчанию не помогла?**

Уже открытый поток может остаться на прежнем источнике. Начните запись заново, проверьте номер источника и активный порт. Поочерёдно скажите что-нибудь в каждый микрофон и прослушайте результат.

## Документация и другие материалы

- Rockchip · PulseAudio V1.0.0 · RK-KF-YF-930 · с. 3–4, 7, 11–12
- [ArmSoM Sige7](https://www.armsom.org/sige7) · [Sige7 Документация платы](https://docs.armsom.org/armsom-sige7)
- [Rockchip PulseAudio: UCM/UCM2 и обнаружение JACK](/ru/articles/181-rockchip-pulseaudio/)
- [PulseAudio · pactl](https://manpages.debian.org/trixie/pulseaudio-utils/pactl.1.en.html)
