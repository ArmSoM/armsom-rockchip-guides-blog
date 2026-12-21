---
title: 'NPU на ArmSoM: RKNN2 и RKNN3 для RK3588, RK3576 и RK3572'
description: 'RKNN2/RKNN3 для проектов ArmSoM Sige7, CM5 и Zero5: YOLO, Android JNI, zero-copy и локальные языковые модели на RK3572.'
evidence_label: Справка по платформе
excerpt: 'RKNN2/RKNN3 для проектов ArmSoM Sige7, CM5 и Zero5: YOLO, Android JNI, zero-copy и локальные языковые модели на RK3572.'
translation_key: rockchip-npu-rknn2-rknn3-getting-started
slug: rockchip-npu-rknn2-rknn3-getting-started
lang: ru
date: '2026-11-17'
author: ArmSoM
category: ai
products: []
reference_products:
- Sige7
- AIM7
- LM7
- CM5
- Sige5
tags:
- RKNN2
- RKNN3
- RK3588
- RK3576
- RK3572
- NPU
- Android
- ArmSoM
- Zero5
content_type: platform-reference
image: /assets/npu-rknn2-rknn3/route-en.webp
social_image: /assets/npu-rknn2-rknn3/route-en.webp
social_image_alt: RKNN2 для RK3588 и RK3576; RKNN3 для RK3572
last_modified_at: '2026-11-26'
---



**Выбирайте программный стек по чипу, который действительно выполняет инференс: RK3588/RK3588S и RK3576 используют RKNN-Toolkit2, а RK3572 — RKNN3-Toolkit.** Если к хосту RK3588 подключён сопроцессор RK1820/RK1828, RKNN3 обслуживает внешний ускоритель. Встроенный NPU хоста по-прежнему работает через RKNN2.

Для компактных устройств с ИИ на периферии ArmSoM разрабатывает **Zero5** на базе RK3572, ориентируясь на форм-фактор Raspberry Pi Zero. Описанный ниже процесс RKNN3 также подходит для предварительной подготовки моделей и приложений проекта Zero5.

Порядок работы в этой статье: выбрать стек, проверить плату, подготовить отдельную среду, запустить эталонную модель и затем встроить её в приложение. За основу взяты RKNN-Toolkit2 2.5.0 и RKNN3-Toolkit 1.2.0. Команды для компьютера рассчитаны на Ubuntu x86_64 и Python 3.10.

> Область применения: справочное руководство для разработчиков Sige7, AIM7 и LM7 на RK3588, а также CM5 и Sige5 на RK3576. Раздел RK3572 основан на официальном SDK платформы. Образ системы, драйвер ядра и Runtime необходимо согласовать отдельно. Проверены документы и исходники примеров; аппаратный тест инференса на ArmSoM не проводился. Результаты стороннего автора не выдаются за измерения ArmSoM.

![Выбор RKNN2 или RKNN3 по чипу, выполняющему инференс](/assets/npu-rknn2-rknn3/route-en.svg)

## 1. Сначала стек, затем установочные пакеты

| Компонент | Ветка RKNN2 | Ветка RKNN3 |
| --- | --- | --- |
| Основные платформы статьи | RK3588/RK3588S, RK3576; официальный список также включает RK3566/3568, RK3562, отдельные семейства RV и RK2118 | RK3572; RK1820/RK1828 работают как сопроцессоры |
| Конвертация на ПК | RKNN-Toolkit2 | RKNN3-Toolkit |
| Библиотеки Runtime | `librknnrt.so` | `librknn3_api.so`; для локального пути RK3572 также используется `librknn3_api_native.so` |
| Отладка с подключённой платой | `rknn_server` | `rknn3-server` для RK3572; `rknn3_transfer_proxy` для связи с RK182X |
| Python на плате | RKNN-Toolkit-Lite2 | RKNN3-Toolkit Lite |
| Файлы моделей в примерах | `.rknn` | `.rknn` и соответствующий `.weight` |
| Большие языковые модели | Отдельный SDK RKNN-LLM | Процессы RKNN3 для LLM и `rkllm3-server`; поддержку модели и платформы проверяют отдельно |

Примеры обеих версий Toolkit могут содержать `from rknn.api import RKNN`. **Одинаковый импорт или расширение файла не означает совместимость формата модели и Runtime.** При смене семейства инструментов или целевого чипа модель следует заново конвертировать из исходного формата, а не переименовывать `.rknn`. Сверяйтесь с конкретным выпуском: [RKNN2](https://github.com/airockchip/rknn-toolkit2/tree/2c723177a94fac65cbc036d722907ddbc91980cf), [RKNN3](https://github.com/airockchip/rknn3-toolkit/tree/141883c8e11b05ef4cca4a69d8a7572c4d855191).

| Продукты ArmSoM | Встроенный NPU | Что проверить в проекте |
| --- | --- | --- |
| [Sige7](https://www.armsom.org/sige7), [AIM7](https://www.armsom.org/aim7), [LM7](https://www.armsom.org/lm7) | RK3588 → RKNN2 | Плата или носитель, питание, охлаждение, образ ОС и драйвер |
| [CM5](https://www.armsom.org/cm5), [Sige5](https://www.armsom.org/sige5) | RK3576 → RKNN2 | Ревизия модуля/носителя, камера, SDK и интерфейс развёртывания |
| [Планы ArmSoM Zero5](/ru/articles/rockchip-rk3572-armsom-zero-preview/) | RK3572 → RKNN3 | Предварительная разработка компактных устройств с ИИ; конфигурации платы и ОС будут уточнены в официальной документации |

Параметры устройств приведены в [документации Sige7](https://docs.armsom.org/armsom-sige7) и [CM5](https://docs.armsom.org/armsom-cm5). Если в прошивке RK3588 есть `librknn3_api.so`, выясните, предназначена ли она для внешнего RK182X. Само присутствие библиотеки не меняет стек встроенного NPU.

## 2. Конвертация, проверка с ПК и самостоятельная работа

![Три этапа: конвертация, проверка с подключённой платой, развёртывание](/assets/npu-rknn2-rknn3/workflow-en.svg)

| Этап | Где выполняется | Необходимый результат |
| --- | --- | --- |
| Конвертация | Среда нужного Toolkit на ПК | Целевая платформа, формат входа, предобработка, калибровка и экспорт |
| Проверка с подключённой платой | ПК и плата | Корректность на реальном устройстве; коммуникационные компоненты для выбранного режима |
| Самостоятельное развёртывание | Runtime/C++ или Lite Python на плате | Приложение управляет моделью, входами, выходами и ресурсами |

`rknn_server` — прокси RKNN2 для отладки с ПК, а не конечное приложение. Самостоятельная программа C/C++ обращается к Runtime напрямую; отсутствие постоянно работающего отладочного сервиса ещё не означает ошибку развёртывания. Для RKNN3 также различайте подключённый и локальный режимы.

Начните с одной фиксированной картинки. Камеру, декодер, сетевые запросы и многопоточность добавляйте после проверки модели. Так проще отделить проблемы модели от захвата, порядка цветов, масштабирования и копирования памяти.

## 3. Сначала проверьте плату Android

Следующие команды только читают сведения; запускаются на компьютере разработчика. На плате Linux проверяйте соответствующие пути `/usr/lib` и `/usr/bin` через SSH: расположение Android `/vendor` не универсально.

```bash
adb devices
adb shell getprop ro.board.platform
adb shell uname -m
adb shell 'ls -l /vendor/lib64/librknn* /vendor/bin/rknn* /dev/rknpu* /dev/dri/renderD*'
adb shell 'cat /sys/kernel/debug/rknpu/version'
```

Последняя команда может не сработать из-за отсутствия смонтированного debugfs, прав или отличий BSP. Узел устройства не обязан называться `/dev/rknpu` или иметь определённый номер `renderD`. Сопоставляйте журналы драйвера, документацию прошивки и фактические узлы. Отсутствие предполагаемого пути не доказывает отсутствие NPU.

Запишите ревизии платы/носителя, источник образа, ядро, драйвер NPU, Runtime и Toolkit. Предпочтительны компоненты одного выпуска SDK. Для смешанных версий проверяйте совместимость, а не превращайте полное совпадение номеров в правило для всех будущих выпусков.

## 4. RK3588 / RK3576: пример работы с RKNN2

### 4.1 Репозитории и отдельная среда Python

Разместите официальные [Toolkit2](https://github.com/airockchip/rknn-toolkit2/tree/2c723177a94fac65cbc036d722907ddbc91980cf) и [Model Zoo](https://github.com/airockchip/rknn_model_zoo/tree/837db8e992815ff8647eadb709f07067f4bc3a71), либо полные соответствующие каталоги SDK, в `~/Projects/rknn-toolkit2` и `~/Projects/rknn_model_zoo`. Если SDK уже скачан, повторная загрузка не нужна, но версии должны соответствовать рассматриваемому выпуску. Предварительно установите Python 3.10 с поддержкой venv.

```bash
python3.10 -m venv ~/venvs/armsom-rknn2
source ~/venvs/armsom-rknn2/bin/activate
cd ~/Projects/rknn-toolkit2/rknn-toolkit2
python -m pip install -r packages/x86_64/requirements_cp310.txt
python -m pip install packages/x86_64/rknn_toolkit2-2.5.0-cp310-cp310-manylinux_2_17_x86_64.manylinux2014_x86_64.whl
python -m pip check
python -c "from rknn.api import RKNN; import importlib.metadata as m; print(m.version('rknn-toolkit2'))"
```

Сначала установите зависимости конкретного выпуска, затем подходящий wheel. `cp310` не подходит Python 3.8, а пакет хоста x86_64 не является пакетом для платы aarch64. Здесь используется venv; изолированные среды можно создать и через Conda.

### 4.2 Запускайте rknn_server, когда он нужен для связи с ПК

Если прошивка уже содержит сервис, проверьте его состояние и не запускайте вторую копию. Если сервиса нет, а отладочная прошивка разрешает запуск NPU-программ из shell, скопируйте Android arm64 бинарник из SDK во временный каталог. Запустите его на переднем плане в отдельном терминале, чтобы видеть ошибки:

```bash
cd ~/Projects/rknn-toolkit2
adb push rknpu2/runtime/Android/rknn_server/arm64/rknn_server /data/local/tmp/rknn_server
adb shell 'chmod +x /data/local/tmp/rknn_server'
adb shell /data/local/tmp/rknn_server
```

Оставьте терминал открытым, а инференс с ПК запускайте в другом. Временный каталог не исправляет отсутствующие библиотеки, права на устройство или политику SELinux. Диагностируйте соответствующий уровень. В серийной прошивке компоненты и запуск интегрируют через сборку BSP; запись в защищённый `/vendor` или отключение защитных политик не должны быть стандартным способом установки.

### 4.3 Первая проверка цели с YOLOv5

Используется `yolov5s_relu.onnx` из официального Model Zoo. До конвертации убедитесь, что присутствуют `datasets/COCO/coco_subset_20.txt` и все перечисленные картинки. Небольшой набор примера подходит для начала, но рабочей модели нужны репрезентативные данные. [Пример и параметры](https://github.com/airockchip/rknn_model_zoo/blob/837db8e992815ff8647eadb709f07067f4bc3a71/examples/yolov5/README.md)

```bash
source ~/venvs/armsom-rknn2/bin/activate
cd ~/Projects/rknn_model_zoo/examples/yolov5/model
bash download_model.sh
cd ../python
python convert.py ../model/yolov5s_relu.onnx rk3588 i8 ../model/yolov5s_relu.rknn
python yolov5.py --model_path ../model/yolov5s_relu.rknn --target rk3588 --img_save
```

`i8` включает квантование. `--img_save` удобен без графического сеанса, тогда как `--img_show` требует дисплея. Для RK3576 на CM5/Sige5 измените **и цель конвертации, и цель инференса**, сохранив модель отдельно:

```bash
python convert.py ../model/yolov5s_relu.onnx rk3576 i8 ../model/yolov5s_relu_rk3576.rknn
python yolov5.py --model_path ../model/yolov5s_relu_rk3576.rknn --target rk3576 --img_save
```

Критерии проверки: завершение без ошибки, классы объектов соответствуют входу, изображение результата доступно для просмотра, в логах указаны ожидаемые цель и версии. Измерения FPS или задержки ArmSoM здесь не приводятся. Далее доступны [развёртывание C/C++](/ru/articles/rknn-v250-sdk-guide-c-deployment/) и [Lite2 на плате](/ru/articles/rknn-v250-sdk-guide-lite-deployment/).

### 4.4 Запустите самостоятельную программу C++ на плате

После успешной проверки с ПК запустите ту же модель в демонстрационной программе Android arm64. Это проверяет прямое использование Runtime приложением. Установите поддерживаемые SDK версии Android NDK и CMake, задайте `ANDROID_NDK_PATH`. Команды выполняются на рабочем ПК; на плате нужны совместимые драйвер, библиотеки и разрешения:

```bash
cd ~/Projects/rknn_model_zoo
: "${ANDROID_NDK_PATH:?Set ANDROID_NDK_PATH to your Android NDK directory}"
./build-android.sh -t rk3588 -a arm64-v8a -d yolov5
adb push install/rk3588_android_arm64-v8a/rknn_yolov5_demo /data/local/tmp/
adb shell 'cd /data/local/tmp/rknn_yolov5_demo && LD_LIBRARY_PATH=./lib ./rknn_yolov5_demo model/yolov5s_relu.rknn model/bus.jpg'
adb pull /data/local/tmp/rknn_yolov5_demo/out.png .
```

Сравните полученный `out.png` с предыдущим результатом: классы, координаты рамок и предобработка должны согласовываться. Для RK3576 на CM5/Sige5 одновременно измените цель сборки, каталог установки и модель. Одной замены имени чипа при сохранении модели RK3588 недостаточно. Затем перенесите инициализацию модели, инференс и постобработку в рабочий поток приложения.

## 5. RK3572: отдельная среда и модель RKNN3

### 5.1 Создайте вторую среду Python

Разместите [RKNN3 Toolkit](https://github.com/airockchip/rknn3-toolkit/tree/141883c8e11b05ef4cca4a69d8a7572c4d855191) и [RKNN3 Model Zoo](https://github.com/airockchip/rknn3-model-zoo/tree/7f8c7d848448fa14cf16ba359ca98405c8bb94b5) в `~/Projects/rknn3-toolkit` и `~/Projects/rknn3-model-zoo`. Если venv сейчас не активна, пропустите первую строку `deactivate`.

```bash
deactivate
python3.10 -m venv ~/venvs/armsom-rknn3
source ~/venvs/armsom-rknn3/bin/activate
cd ~/Projects/rknn3-toolkit/rknn3-toolkit
python -m pip install -r packages/requirements_cp310-1.2.0.txt
python -m pip install packages/x86_64/rknn3_toolkit-1.2.0-cp310-cp310-manylinux2014_x86_64.whl
python -m pip check
python -c "from rknn.api import RKNN; import importlib.metadata as m; print(m.version('rknn3-toolkit'))"
```

Проверенные зависимости Python 3.10 требуют `numpy<=1.26.4` для RKNN2 2.5.0 и `numpy>=2.0` для RKNN3 1.2.0. Совмещать их в одной среде нельзя. После импорта проверьте имя установленного пакета и версию: иначе можно незаметно загрузить другой модуль `rknn`.

Эти команды проверяют компоненты подключённого режима на RK3572 Android; пути уточняйте по BSP. Далее запускается локальный C++ demo, а не приложение на основе отладочного сервиса ПК:

```bash
adb shell 'ls -l /vendor/lib64/librknn3_api.so /vendor/lib64/librknn3_api_native.so'
adb shell 'ps -A | grep -E "rknn_server|rknn3-server"'
```

Список процессов показывает только наличие работающего сервиса, но не совместимость версий. Сверяйте состав SDK, журналы запуска и комплектные бинарные файлы. Не считайте `rknn3-server -v` универсальной командой, которая только печатает версию. Если для проверки с ПК нужен отсутствующий сервис, на разрешающем отладку образе можно временно запустить официальный бинарный файл Android arm64:

```bash
cd ~/Projects/rknn3-toolkit
adb push rknn3-runtime/rknn3-server/Android/arm64-v8a/rknn3-server /data/local/tmp/rknn3-server
adb shell 'chmod +x /data/local/tmp/rknn3-server'
adb shell /data/local/tmp/rknn3-server
```

Оставьте терминал открытым для просмотра ошибок запуска. Не создавайте второй экземпляр уже работающего сервиса. Отсутствующие библиотеки и права доступа к устройству всё равно требуют настройки конкретного BSP. Самостоятельная программа C++ в этом разделе обращается непосредственно к Runtime.

### 5.2 Явно выберите YOLOv6 для RK3572

Официальное руководство 1.2.0 использует **`yolov6n.onnx`** для RK3572. В проверенном скрипте загрузки активирована команда для оптимизированного под RK182X файла `yolov6n_rknn3.onnx`, а строка стандартной модели закомментирована. Поэтому запуск скрипта по умолчанию не гарантирует нужную модель. Ниже используется адрес стандартной модели из этого же скрипта:

```bash
source ~/venvs/armsom-rknn3/bin/activate
cd ~/Projects/rknn3-model-zoo/examples/yolov6/model
wget -O yolov6n.onnx https://ftrg.zbox.filez.com/v2/delivery/data/95f00b0fc900458ba134f8b180b3f7a1/examples/yolov6/yolov6n.onnx
cd ../python
python convert.py ../model/yolov6n.onnx rk3572 i8
ls -lh ../model/yolov6n.rknn ../model/yolov6n.weight
```

Убедитесь, что `.rknn` и `.weight` получены одной конвертацией. Старая строка справки `convert.py` перечисляет только `rk1820`, но руководство 1.2.0 явно приводит `rk3572`, а скрипт передаёт этот аргумент в `target_platform`. [Официальная документация](https://github.com/airockchip/rknn3-toolkit/tree/141883c8e11b05ef4cca4a69d8a7572c4d855191/doc) · [Проверенный скрипт](https://github.com/airockchip/rknn3-model-zoo/blob/7f8c7d848448fa14cf16ba359ca98405c8bb94b5/examples/yolov6/python/convert.py)

### 5.3 Соберите и запустите пример Android arm64

Установите CMake и поддерживаемый SDK выпуск Android NDK, затем задайте в `ANDROID_NDK_PATH` реальный каталог NDK. На плате нужны согласованные Runtime, драйвер и права выполнения. Скрипт сборки заново формирует собственный установочный каталог demo.

```bash
cd ~/Projects/rknn3-model-zoo
: "${ANDROID_NDK_PATH:?Set ANDROID_NDK_PATH to your Android NDK directory}"
./build-android.sh -t rk3572 -a arm64-v8a -b Release -d yolov6
adb push install/rk3572_android_arm64-v8a/rknn_yolov6_demo /data/local/tmp/
```

Запустите программу в shell платы, затем вернитесь на компьютер и заберите изображение:

```bash
adb shell
cd /data/local/tmp/rknn_yolov6_demo
export LD_LIBRARY_PATH=./lib${LD_LIBRARY_PATH:+:$LD_LIBRARY_PATH}
./rknn_yolov6_demo model/yolov6n.rknn model/yolov6n.weight model/bus.jpg 1
exit
adb pull /data/local/tmp/rknn_yolov6_demo/out.png .
```

Последний аргумент `1` — маска ядер примера, соответствующая конвертации с `core_num=1`. Не переносите многопроцессорную маску другой платформы. Проверьте `out.png`, классы, уверенность и координаты, сохраните журналы. Официальный пример вывода или чужое время выполнения не являются замерами вашей платы.

Для Linux нужны соответствующие `build-linux.sh`, кросс-компилятор aarch64 и Linux Runtime. Нельзя просто перенести Android ELF и библиотеки. Подробности API и освобождения ресурсов — в [руководстве Runtime RKNN3](/ru/articles/rknn3-v120-runtime-c-lifecycle/).

### 5.4 Локальная LLM на RK3572: HTTP-интерфейс для подготовленной модели

После запуска YOLO можно перейти к отдельному процессу подготовки языковой модели. `rkllm3-server` обслуживает LLM/VLM: загрузка модели детекции не превращает её в чат-сервис. Сначала подготовьте модель для RK3572 совместимыми инструментами RKNN3. Обычно нужны `.rknn`, `.weight` и токенизатор `.gguf`; при раздельных весах эмбеддинга также нужен `.embed.bin`. Все файлы должны относиться к одной конфигурации экспорта.

Команда ниже основана на примере Qwen2.5-3B из RKLLM3 Server V1.2.0 и предполагает наличие подходящего комплекта модели. Подставьте фактические имена файлов, предварительно проверив поддержку модели, потребление памяти и длину контекста на целевой платформе. Выполняйте команду **на плате, где работает сервис**:

```bash
./rkllm3-server \
  -m qwen2.5-3b.rknn \
  --weight qwen2.5-3b.weight \
  --vocab qwen2.5-3b.tokenizer.gguf \
  --embed qwen2.5-3b.embed.bin \
  --host 127.0.0.1 --port 8080 \
  -c 768 --n-predict 512
```

`-c 768` и `--n-predict 512` — параметры примера, а не рекомендации для любой модели. В аргументе командной строки используется дефис: `--n-predict`. Аргументы запуска и поля JSON-запроса относятся к разным интерфейсам. Оставьте сервис работающим и откройте ещё один терминал на плате:

```bash
curl --fail --max-time 10 http://127.0.0.1:8080/health
curl --fail --max-time 10 http://127.0.0.1:8080/v1/models
curl --fail --max-time 120 http://127.0.0.1:8080/v1/chat/completions \
  -H 'Content-Type: application/json' \
  -d '{"messages":[{"role":"user","content":"Hello"}],"stream":false,"max_tokens":128}'
```

Дождитесь загрузки модели, проверьте состояние сервиса, список моделей и короткий ответ. После этого проверяйте потоковую выдачу, тайм-ауты и параллельные запросы. Адрес `127.0.0.1` ограничивает доступ текущим устройством. Для отладки с ПК через ADB перенаправьте порт:

```bash
adb forward tcp:8080 tcp:8080
curl --fail --max-time 10 http://127.0.0.1:8080/health
```

Теперь локальный адрес ПК ведёт через ADB на плату. Без перенаправления это разные устройства. Дополнительные модели и поведение сервиса рассмотрены в [руководстве по RKLLM3](/ru/articles/rknn3-v120-rkllm-server/) и [официальной документации](https://github.com/airockchip/rknn3-toolkit/blob/141883c8e11b05ef4cca4a69d8a7572c4d855191/doc/EN/06_RKLLM3_Server_User_Guide_V1.2.0.pdf).

### 5.5 ArmSoM Zero5: ИИ на периферии в компактном устройстве

ArmSoM Zero5 — наш планируемый продукт на базе RK3572 в форм-факторе Zero для разработчиков небольших устройств с локальным инференсом. Программную часть можно готовить до окончательного проектирования корпуса: выбрать модель, проверить операторы RKNN3 и определить захват данных, передачу результатов и взаимодействие с приложением.

Для Zero5 стоит рассмотреть следующие направления:

- **Компактные узлы машинного зрения:** детекция, классификация и запуск действий по событиям. Сначала проверьте фиксированное изображение, затем захват камеры и непрерывный инференс.
- **Блоки восприятия роботов:** передача распознанных объектов и состояний задачам верхнего уровня. Управление движением и безопасность проектируются отдельно с учётом своих требований реального времени.
- **Автономные интерактивные терминалы:** умный дом, настольные помощники и переносные устройства с локальным распознаванием или языковой моделью. Память, задержку и охлаждение оценивайте для фактической модели.

Zero5 здесь описывается как планируемый продукт. Окончательные интерфейсы, варианты памяти, образы ОС и доступность будут объявлены отдельно. Команды, рассматривающие эту плату, могут заранее подготовить конвертацию RKNN3 и интерфейсы приложения, а затем завершить интеграцию по документации платы.

[Планы ArmSoM Zero5 на RK3572 в форм-факторе Zero](/ru/articles/rockchip-rk3572-armsom-zero-preview/) · [Серия по аппаратному проектированию RK3572](/ru/articles/rk3572-hardware-design-series/) · [Связаться с ArmSoM по проекту и срокам продукта](https://www.armsom.org/)

## 6. Интеграция NPU в Android-приложение

Сначала определите вызывающую сторону: APK с камерой, общий системный процесс или клиент локальной языковой модели. От этого зависят владение моделью, доступ к устройству, передача результатов и восстановление после ошибок.

![Три способа интеграции NPU с Android: JNI, системный сервис и локальный HTTP](/assets/npu-rknn2-rknn3/android-en.svg)

| Способ | Типичная задача | Распределение ответственности |
| --- | --- | --- |
| APK + JNI/NDK | Детекция с камеры, интерактивное зрение | Java/Kotlin управляет интерфейсом и входом; C/C++ — моделью, тензорами и Runtime |
| Процесс vendor + IPC | Общий инференс для нескольких приложений | BSP задаёт запуск и доступ; сервис управляет моделями, очередями и восстановлением |
| Локальный HTTP + RKLLM3 | Чат или языковая часть голосового помощника | Клиент отправляет запросы; сервис выполняет LLM/VLM-инференс и ведёт сессии |

### 6.1 RKNN2: структура официального APK-примера

Официальный [пример YOLOv5 для Android APK](https://github.com/airockchip/rknn-toolkit2/tree/2c723177a94fac65cbc036d722907ddbc91980cf/rknpu2/examples/rknn_yolov5_android_apk_demo) перечисляет RK3588, RK3566/RK3568 и RK3562. Цепочка «камера → предобработка RGA → NPU → отображение» помогает понять границу Java/JNI. Проекты RK3576 на CM5/Sige5 требуют отдельной проверки образа и переноса; список платформ примера нельзя автоматически расширять.

| Часть проекта | Путь или настройка | Что проверить |
| --- | --- | --- |
| Runtime и предобработка | `app/src/main/jniLibs/arm64-v8a/` | `librknnrt.so` и совместимая `librga.so`, если используется RGA |
| Заголовок NPU | `app/src/main/cpp/rknn_api.h` | Соответствие подключённой Runtime |
| Библиотека JNI | `rknn4j` в `app/CMakeLists.txt` | Связывание с Runtime, необходимой RGA и Android `log` |
| ABI | `abiFilters "arm64-v8a"` | Одинаковая архитектура APK, нативного кода и всех зависимостей |
| Обёртка Java | `InferenceWrapper` | Согласованный жизненный цикл инициализации, инференса и освобождения |
| Камера и файлы | Manifest и разрешения времени выполнения | Требования к камере и хранению файлов для выбранного Android |

В этом снимке проекта задано `minSdkVersion 25`; это настройка примера, а не общее требование RKNN. README требует драйвер RGA новее 1.2.4 и `librga.so` новее 1.4 — проверьте их вместе с конкретным BSP. Старые разрешения на хранилище и настройки Gradle следует адаптировать.

Загружайте модель при инициализации, а непрерывный инференс выполняйте в рабочем потоке. Перед передачей результата интерфейсу скопируйте или преобразуйте его в данные, которыми управляет Java. Не загружайте модель и не ждите NPU в UI-потоке. Если камера быстрее инференса, ограничьте очередь, чтобы на экран не попадали всё более старые кадры.

### 6.2 Сначала обычный C API, затем оптимизация копирования

Ниже показан порядок вызовов RKNN2, а не готовая компилируемая программа. Проверяйте код возврата на каждом шаге и освобождайте уже полученные ресурсы при ошибках.

```text
rknn_init
  -> rknn_query (input/output count, shape, type, layout)
  -> preprocess input
  -> rknn_inputs_set
  -> rknn_run
  -> rknn_outputs_get
  -> postprocess / copy results
  -> rknn_outputs_release
  -> rknn_destroy (after the last inference)
```

Запрашивайте атрибуты всех входов и выходов: у модели может быть несколько выходных тензоров. После обработки или копирования данных из `rknn_outputs_get` вызывайте `rknn_outputs_release`. Освобождённые указатели больше использовать нельзя; JNI также не должен передавать Java нативную память с завершившимся сроком жизни.

### 6.3 Zero-copy: размер в байтах, шаг строки и формат

В видеоконвейере `rknn_create_mem`, `rknn_set_io_mem` и импорт внешних буферов позволяют сократить копирование. **`n_elems` — число элементов, а не универсальный размер буфера в байтах.** FP16, FP32, выравнивание строк и нативный формат выхода могут давать другие размеры.

Уточните, относятся ли атрибуты к логическому или нативному тензору, затем проверьте тип, layout, шаг строки, размер памяти и соответствие выхода RGA входу NPU. Используйте `size`, `size_with_stride` и другие поля согласно выбранному режиму API. При изменении типа или layout пересчитывайте размер, а не передавайте `n_elems` во все операции выделения памяти.

Zero-copy сам по себе не решает задачи когерентности кеша, квантованной постобработки и владения памятью. Получите правильный результат обычным API, затем заменяйте отдельные этапы при неизменном входе и измеряйте эффект. Подробнее: [zero-copy в RKNN2](/ru/articles/rknn-v250-sdk-guide-zero-copy/), [официальный заголовок Runtime](https://github.com/airockchip/rknn-toolkit2/blob/2c723177a94fac65cbc036d722907ddbc91980cf/rknpu2/runtime/Android/librknn_api/include/rknn_api.h).

### 6.4 Системный процесс: зависимости сборки и права выполнения

Если BSP уже определяет модуль `librknnrt`, следующий фрагмент объявляет исполняемый файл vendor. Логику инференса необходимо реализовать в `main.cpp`: это фрагмент сборочной интеграции, а не готовый Binder-сервис.

```bp
cc_binary {
    name: "armsom_npu_demo",
    srcs: ["main.cpp"],
    shared_libs: ["librknnrt", "liblog"],
    vendor: true,
}
```

Добавьте устанавливаемые модули в конфигурацию продукта:

```makefile
PRODUCT_PACKAGES += librknnrt armsom_npu_demo
```

Имена модулей и доступность для vendor сверяйте с `Android.bp` своего SDK. Постоянному сервису также нужны конфигурация init, учётная запись процесса, домен SELinux, доступ к устройству и восстановление. Для APK нужен интерфейс IPC. Успешная сборка или запуск из adb shell не подтверждают доступ обычного APK к тому же устройству. [Изоляция библиотек Android](https://source.android.com/docs/core/architecture/vndk/linker-namespace) · [SELinux](https://source.android.com/docs/security/features/selinux)

`rknn_server` служит прокси для отладки с ПК; приложению, напрямую вызывающему Runtime, его постоянная работа не требуется. Имена и права узлов устройств определяются BSP. Не открывайте запись всем процессам и не отключайте SELinux как универсальный способ развёртывания.

### 6.5 RK3572: JNI с библиотеками и жизненным циклом RKNN3

Библиотеки Android arm64 находятся в `rknn3-runtime/rknn3-api/Android/arm64-v8a/`. Для локального инференса RK3572 нужны совместимые `librknn3_api.so`, `librknn3_api_native.so` и `rknn3_api.h`. Архитектура Java/Kotlin → JNI → C API сохраняется, но загрузку модели, вызовы и управление тензорами нужно реализовать по RKNN3.

```text
rknn3_init
  -> rknn3_load_model_from_path (.rknn + .weight)
  -> rknn3_model_init
  -> rknn3_query
  -> allocate/configure input and output tensors
  -> rknn3_mem_sync (TO_DEVICE, when required)
  -> rknn3_run
  -> rknn3_mem_sync (FROM_DEVICE, when required)
  -> postprocess / copy results
  -> rknn3_destroy_mem (application-owned tensor memory)
  -> rknn3_destroy
```

Необходимость явной синхронизации кеша определяется флагами выделения памяти и документацией Runtime. Направления синхронизации после записи входа CPU и перед чтением выхода CPU различаются. Завершите инференс и освободите управляемую приложением память тензоров до уничтожения контекста. См. [жизненный цикл RKNN3 Runtime](/ru/articles/rknn3-v120-runtime-c-lifecycle/) и [официальный заголовок](https://github.com/airockchip/rknn3-toolkit/blob/141883c8e11b05ef4cca4a69d8a7572c4d855191/rknn3-runtime/rknn3-api/include/rknn3_api.h).

### 6.6 Android-клиент локального LLM-сервиса

Языковой клиент может обращаться к `http://127.0.0.1:8080/v1/chat/completions` через OkHttp или Retrofit без NPU JNI внутри APK. Модельный сервис должен работать на том же Android-устройстве. Клиент обрабатывает тайм-ауты, отмену, потоковые ответы и перезапуск сервиса.

Объявите сетевое разрешение в manifest:

```xml
<uses-permission android:name="android.permission.INTERNET" />
```

Также проверьте политику незашифрованного HTTP в целевой версии Android. Если для loopback требуется исключение, ограничьте его область, не разрешая HTTP для всех доменов. [Настройка сетевой безопасности Android](https://developer.android.com/privacy-and-security/security-config)

Этот интерфейс предназначен для LLM/VLM. HTTP-обёртке YOLO нужен отдельный протокол изображения, предобработки и результатов детекции; произвольные файлы моделей не являются запросами к чату.

## 7. RKNN2 и RKNN3: похожие понятия, разные API

| Этап | RKNN2 | RKNN3 |
| --- | --- | --- |
| Контекст и модель | `rknn_init` | `rknn3_init` → `rknn3_load_model_from_path` → `rknn3_model_init` |
| Запрос атрибутов | `rknn_query` | `rknn3_query` |
| Обычный инференс | `rknn_inputs_set` → `rknn_run` → `rknn_outputs_get` | Подготовить массивы входных и выходных `rknn3_tensor`, вызвать `rknn3_run` |
| Память | `rknn_create_mem`, `rknn_set_io_mem`, `rknn_destroy_mem` | `rknn3_create_mem`, `rknn3_mem_sync`, `rknn3_destroy_mem` |
| Освобождение | `rknn_outputs_release` для обычных выходов; в конце `rknn_destroy` | Освобождение тензоров по правилам владения; в конце `rknn3_destroy` |

Ещё одна частая ошибка — путать **число ядер и маску ядер**. В RKNN2 для RK3588 каждый бит выбирает одно из трёх ядер. Десятичное `3`, то есть `0x3`, выбирает ядра 0 и 1, а не все три.

```text
RKNN2 / RK3588
core 0       = 0x1
core 1       = 0x2
core 2       = 0x4
core 0+1     = 0x3
core 0+1+2   = 0x7

RKNN3 / RK3572 example
conversion: core_num = 1
runtime:    run_core_mask = 0x1
```

Пример RKNN3 выше относится к RK3572: переносить в него многоядерные настройки RK182X нельзя. В RKNN2 также есть AUTO/ALL; используйте их согласно поддержке платформы, модели и Runtime. Большее число назначенных ядер не означает пропорциональное ускорение полного цикла обработки.

## 8. Диагностика по уровням

| Симптом | Что проверить в первую очередь |
| --- | --- |
| `No module named 'torch'` | Правильная venv, полный список зависимостей выпуска, случайное применение `--no-deps` |
| Нет `libcublas.so` или похожей зависимости | Сборка PyTorch и зависимости; если CUDA не нужна, подходящая официальная CPU-сборка |
| Импорт работает, связи с платой нет | Авторизация ADB, кабель/порт, сервис, Runtime, права и логи |
| `.rknn` не загружается | Семейство Toolkit, целевой чип, версия экспорта, соответствующий `.weight` RKNN3 |
| Неверные объекты | RGB/BGR, resize/padding, нормализация, layout тензора, калибровка, постобработка |
| Картинка работает, видео тормозит | Отдельные измерения захвата, предобработки, инференса, постобработки, копирования и вывода |
| Нельзя записать в `/vendor` | Политика раздела и интеграция BSP; shell-тест не доказывает права серийного APK |
| APK: ошибка `2 files found` | Проверьте, не добавляется ли одна `.so` одновременно через jniLibs и CMake IMPORTED; оставьте один источник упаковки согласно Gradle |
| Ошибка core number / core mask | Различайте число ядер при конвертации и битовую маску выполнения; проверьте одноядерную конфигурацию RK3572 |
| APK не загружает библиотеку или пишет `avc: denied` | Разделяйте ABI/зависимости, linker namespace, права устройства и SELinux; проверяйте фактическую идентичность процесса |

Например, только в среде RKNN2 с Python 3.10, при отсутствии потребности в CUDA и допустимости этой версии для проекта, можно выбрать CPU-пакет по официальной инструкции. Это не обязательная переустановка для всех:

```bash
python -m pip install --force-reinstall torch==2.4.0 --index-url https://download.pytorch.org/whl/cpu
python -m pip check
```

[Официальная установка версий PyTorch](https://pytorch.org/get-started/previous-versions/). Для офлайн-работы подготовьте все зависимости под ту же архитектуру/Python, модели, изображения калибровки и файлы репозиториев. Одного wheel для воспроизводимой среды недостаточно.

[Упаковка нативных библиотек Android](https://developer.android.com/studio/projects/gradle-external-native-builds#jniLibs)

## 9. Сохраните воспроизводимую исходную точку

Сохраните данные платы/носителя, образ ОС, версии Toolkit/Runtime/сервиса/драйвера, коммиты репозиториев, контрольные суммы модели и входа, предобработку, команды и результаты. Разделяйте первую загрузку, прогретый инференс и полный цикл обработки; без этих условий два значения FPS обычно нельзя напрямую сравнивать.

Выберите основу проекта: [CM5](https://www.armsom.org/cm5), [Sige5](https://www.armsom.org/sige5), [Sige7](https://www.armsom.org/sige7). Дальнейшее чтение: [YOLOv5 и оценка точности RKNN2](/ru/articles/rknn-v250-sdk-quickstart-yolov5/), [платформы и стек RKNN3](/ru/articles/rknn3-v120-platform-guide/).
