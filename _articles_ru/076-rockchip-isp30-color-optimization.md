---
title: "Оптимизация цвета Rockchip ISP30: полное руководство AWB, CCM и 3DLUT"
description: "Полный материал ISP30 V3.0.2: белые точки и стратегия AWB, калибровка и журналы, матрицы CCM и цветовые различия, инструменты и примеры 3DLUT."
translation_key: "076-rockchip-isp30-color-optimization"
slug: "076-rockchip-isp30-color-optimization"
lang: "ru"
date: "2026-10-19"
author: "ArmSoM Editorial · Rockchip source documentation"
category: "camera"
products: []
tags: ["Rockchip", "ISP30", "AWB", "CCM", "3DLUT"]
keywords: "ArmSoM Rockchip ISP30 AWB CCM 3DLUT"
excerpt: "Полный материал ISP30 V3.0.2: белые точки и стратегия AWB, калибровка и журналы, матрицы CCM и цветовые различия, инструменты и примеры 3DLUT."
---

{% raw %}

# Оптимизация цвета Rockchip ISP30: полное руководство AWB, CCM и 3DLUT

Статья полностью сохраняет техническую часть (стр.9–84 PDF) английского V3.0.2 объёмом 84 страницы. Китайский исходник не предоставлен. Китайская и русская версии полностью переводят техническую часть и используют те же отдельные оригинальные рисунки английского PDF, включая имеющиеся китайские подписи. Восстановлены пропущенные при извлечении векторные формулы стр.64; формулы, таблицы и код редактируемы. Обрезанные в самом исходнике префиксы/концы журналов и неотрисованные ссылки на рисунки не дополняются догадками.

Это справочник платформы для ArmSoM без аппаратной проверки. Проверьте плату, SoC, ISP, Sensor, SDK/BSP, AIQ, IQ Tool и ядро. Таблица стр.2 указывает RK3566/RK3568 с пустым полем ядра; стр.9 — ISP30/RK3588, стр.77 — RK1109. Противоречия сохранены, а не распространены на все платы ArmSoM. Результаты примеров исходника не являются измерениями ArmSoM. Код, настройка камеры и обновление IQ не выполнялись.

Сохранённая техническая история: V2.0.0 переводит IQ XML в JSON, поддерживает AIQ V2.0x60.0 и IQ Tool V2.0.2; V2.0.1 адаптирует ISP21/RK356X; V3.0.0 — ISP30/RK3588; V3.0.1 удаляет ручную JSON-конфигурацию CCM/3DLUT, оставляя онлайн только автоматический режим; V3.0.2 использует IQ Tool V2.1.0 для моделирования AWB. Примеры XML, указания на неподдерживаемые функции и ссылки на разные ISP в тексте сохранены по исходнику.

| SoC | Ядро (стр.2 оригинала) |
|---|---|
| RK3566 / RK3568 | Поле исходника пусто; не указано |

[EDITORIAL-NOTES](/docs/rockchip-isp30-color-optimization/EDITORIAL-NOTES.md). [ArmSoM](https://docs.armsom.org/) · [Rockchip Linux](https://github.com/rockchip-linux)

<!-- Source EN PDF p.9, block 0 -->

## 1 Обзор

<!-- Source EN PDF p.9, block 1 -->

Модули цветовой настройки ISP30 включают автоматический баланс белого AWB, цветокоррекцию CC и трёхмерную таблицу поиска 3dlut.

<!-- Source EN PDF p.9, block 2 -->

Модули CCM и 3DLUT ISP21 (RK3566/RK3568) и ISP20 (RV1126/RV1109) не различаются; при настройке AWB нужно учитывать следующее:

<!-- Source EN PDF p.9, block 3 -->

(1) ISP21 не поддерживает настройку нескольких подокон Multiwindow.

<!-- Source EN PDF p.9, block 4 -->

(2) Алгоритм 3dyuv обновлён.

<!-- Source EN PDF p.9, block 5 -->

(3) Дополнительная область позволяет только исключать белые точки, но не использовать их как дополнительный источник.

<!-- Source EN PDF p.9, block 6 -->

(4) Добавлены разные веса белых точек в зависимости от яркости.

<!-- Source EN PDF p.9, block 7 -->

(5) Добавлены веса блоков.

<!-- Source EN PDF p.9, block 8 -->

(6) В XY для каждого источника задаются два размера области, на один меньше, чем в ISP20.

<!-- Source EN PDF p.9, block 9 -->

Модули CCM и 3DLUT ISP30 (RK3588) и ISP21 (RK3566/RK3568) не различаются, но для 3DLUT добавлены инструменты (см. описание модуля). Различия настройки AWB:

<!-- Source EN PDF p.9, block 10 -->

(1) Дополнительная область поддерживает как исключение белых точек, так и дополнительный источник.

<!-- Source EN PDF p.9, block 11 -->

(2) В инструменте обновлена настройка порогов YUV (см. пример 2).

<!-- Source EN PDF p.9, block 12 -->

## 2 AWB

<!-- Source EN PDF p.9, block 13 -->

### 2.1 Описание функции

<!-- Source EN PDF p.9, block 14 -->

Автоматический баланс белого рассчитывает WB gain каналов R/G/B и умножает на него RGB, восстанавливая чистый белый из белого, изменённого освещением. Это согласует цвет изображения с реальным цветом объекта при разных источниках света. При наличии белых точек WB gain вычисляется по их автоматическому обнаружению, при отсутствии — методом однотонных цветов. Хроматическая адаптация изменяет цель коррекции для соответствия восприятию человека; настройка тона меняет общий оттенок по предпочтению. AWB состоит из аппаратной статистики и программной стратегии, показанных на схеме.

<!-- Source EN PDF p.10, block 15 -->

![Рисунок английского исходника, PDF p.10, #15](/docs/rockchip-isp30-color-optimization/assets/en-p10-figure1.webp)

*Рисунок английского исходника, PDF p.10, #15.*

<!-- Source EN PDF p.10, block 16 -->

Рисунок: процесс AWB.

<!-- Source EN PDF p.10, block 17 -->

### 2.2 Основные параметры

<!-- Source EN PDF p.10, block 18 -->

Параметры ISP21 находятся в узле wb_v21 файла IQ JSON (здесь исходник указывает ISP21).

<!-- Source EN PDF p.10, block 19 -->

#### 2.2.1 Включение коррекции и выбор режима баланса белого

<!-- Source EN PDF p.10, block 20 -->

В узле control.

<!-- Source EN PDF p.11, block 21 -->

| Имя | Описание |
|---|---|
| bypass | Значение 0 или 1. 0: выполнять коррекцию баланса белого с усилением, определяемым mode; 1: не выполнять коррекцию. |
| mode | CALIB_WB_MODE_AUTO либо CALIB_WB_MODE_MANUAL. CALIB_WB_MODE_MANUAL использует ручное усиление; CALIB_WB_MODE_AUTO вычисляет усиление алгоритмом автоматического баланса белого. |

<!-- Source EN PDF p.11, block 22 -->

#### 2.2.2 Параметры ручного баланса белого

<!-- Source EN PDF p.11, block 23 -->

В узле manualPara.

<!-- Source EN PDF p.11, block 24 -->

| Имя | Описание |
|---|---|
| mode | CALIB_MWB_MODE_CCT, CALIB_MWB_MODE_WBGAIN либо CALIB_MWB_MODE_SCENE. |
| cfg.wbgain | Диапазон [0.5-3.9]. Применяется к ручному балансу белого при mode == CALIB_MWB_MODE_WBGAIN. |
| cfg.scene | CALIB_WB_SCENE_INCANDESCENT (источник A), CALIB_WB_SCENE_FLUORESCENT (CWF), CALIB_WB_SCENE_WARM_FLUORESCENT (U30), CALIB_WB_SCENE_DAYLIGHT (D65), CALIB_WB_SCENE_CLOUDY_DAYLIGHT (D50), CALIB_WB_SCENE_TWILIGHT (HZ) либо CALIB_WB_SCENE_SHADE (D75). Применяется к ручному балансу при Mode == CALIB_MWB_MODE_SCENE. |
| cfg.cct | CCT: [0-10000]; CCRI: [-2,2]. CCRI 0 приблизительно соответствует источнику на планковской траектории диаграммы цветности. Применяется при Mode == CALIB_MWB_MODE_CCT. |

<!-- Source EN PDF p.11, block 25 -->

Примеры конфигураций:

<!-- Source EN PDF p.12, block 26 -->

```text
Auto White Balance + White Balance Correction Enabled (recommended)
control.bypass = 0;
control.mode = CALIB_WB_MODE_AUTO;
White balance correction is not enabled
control.wbBypass = 1;
Manual white balance + white balance correction enabled
control.wbBypass = 0;
control.mode = CALIB_WB_MODE_MANUAL;
manualPara.mode = CALIB_MWB_MODE_WBGAIN;
manualPara.cfg.wbgain = [1,1,1,1];
```

<!-- Source EN PDF p.12, block 27 -->

#### 2.2.3 Параметры автоматического баланса белого

<!-- Source EN PDF p.12, block 28 -->

Следующие параметры относятся к автоматическому режиму и находятся в autoPara (состав ISP20/ISP21 различается) и autoExtPara (состав одинаков). Далее описаны поля этих двух структур.

<!-- Source EN PDF p.12, block 29 -->

#### 2.2.4 hdrPara

<!-- Source EN PDF p.12, block 30 -->

Соответствует autoPara.hdrPara. Для HDR Sensor можно выбрать длинный, средний или короткий кадр для статистики баланса белого; рекомендуется автоматический режим.

<!-- Source EN PDF p.12, block 31 -->

| Имя | Описание |
|---|---|
| frameChooseMode | CALIB_AWB_INPUT_RAW_FIXED, CALIB_AWB_INPUT_RAW_AUTO, CALIB_AWB_INPUT_BAYERNR либо CALIB_AWB_INPUT_DRC. RAW_FIXED фиксирует длинный/короткий raw через frameChoose; RAW_AUTO выбирает их автоматически; BAYERNR использует выход bayer2dnr; DRC — выход DRC. |
| frameChoose | Действует в HDR при frameChooseMode CALIB_AWB_INPUT_RAW_FIXED. Для двух кадров HDR: 0 выбирает короткий raw_in_short; 1 — длинный raw_in_long- для статистики баланса белого (конечный дефис сохранён из оригинала). |

<!-- Source EN PDF p.12, block 32 -->

#### 2.2.5 limitRange

<!-- Source EN PDF p.12, block 33 -->

(1) autoPara.limitRange в JSON задаёт диапазон пикселей для статистики белых точек; остальные не учитываются. Расширение диапазона увеличивает число точек; для повышения точности исключают слишком тёмные и слишком светлые. Диапазоны задаются для разных уровней освещения, фактический получается линейной интерполяцией.

<!-- Source EN PDF p.13, block 34 -->

| Имя | Описание |
|---|---|
| lumaValue | Освещённость в диапазоне 0-255000. |
| maxR | Верхняя граница R; рекомендуется 255-black level-3, максимум 255. |
| minR | Нижняя граница R; рекомендуется 3, минимум 0. |
| maxG | Верхняя граница G; рекомендуется 255-black level-3, максимум 255. |
| minG | Нижняя граница G; рекомендуется 3, минимум 0. |
| maxB | Верхняя граница B; рекомендуется 255-black level-3, максимум 255. |
| minB | Нижняя граница B; рекомендуется 3, минимум 0. |
| maxY | Верхняя граница Y; рекомендуется 255-black level-3, максимум 255. |
| minY | Нижняя граница Y; рекомендуется 3, минимум 0. |

<!-- Source EN PDF p.13, block 35 -->

#### 2.2.6 mainWindow

<!-- Source EN PDF p.13, block 36 -->

Главное окно статистики AWB соответствует autoPara.mainWindow в JSON; рекомендуется автоматическая настройка. В специальных случаях, например при сильной цветовой неравномерности по краям широкоугольного объектива, размер окна можно задать вручную для уменьшения влияния на статистику.

<!-- Source EN PDF p.13, block 37 -->

| Имя | Описание |
|---|---|
| mode | CALIB_AWB_WINDOW_CFG_FIXED либо CALIB_AWB_WINDOW_CFG_AUTO. AUTO автоматически задаёт окно размером RAW и рекомендуется; FIXED задаёт пользовательский размер. |
| window | Включается при mode 1. window=[h_offset,v_offset,h_size,v_size]; h и v означают горизонталь и вертикаль, компоненты в диапазоне 0-1. [0, 0, 1, 1] выбирает всё окно размером RAW. |

<!-- Source EN PDF p.14, block 38 -->

#### 2.2.7 downScaleMode

<!-- Source EN PDF p.14, block 39 -->

Соответствует autoPara.downScaleMode в JSON.

<!-- Source EN PDF p.14, block 40 -->

| Имя | Описание |
|---|---|
| downScaleMode | CALIB_AWB_DS_4X4 либо CALIB_AWB_DS_8X8. Первый подаёт raw после уменьшения 4×4 в статистику AWB, ds_w и ds_h равны 4. Второй выполняет уменьшение 8×8, ds_w и ds_h равны 8; это значение по умолчанию. |

<!-- Source EN PDF p.14, block 41 -->

#### 2.2.8 lscBypassEnable

<!-- Source EN PDF p.14, block 42 -->

Соответствует autoPara.lscBypassEnable в JSON.

<!-- Source EN PDF p.14, block 43 -->

| Имя | Описание |
|---|---|
| lscBypassEnable | 0 или 1. 0: LSC пути статистики баланса белого отключена; 1: включена. Не влияет на LSC основного пути ISP. |

<!-- Source EN PDF p.14, block 44 -->

#### 2.2.9 blkStatisticsEnable

<!-- Source EN PDF p.14, block 45 -->

Соответствует autoPara.blkStatisticsEnable в JSON.

<!-- Source EN PDF p.14, block 46 -->

| Имя | Описание |
|---|---|
| blkStatisticsEnable | 0 или 1. 0: статистика баланса белого блоков 15×15 отключена; 1: включена. |

<!-- Source EN PDF p.14, block 47 -->

#### 2.2.10 blkMeasureMode

<!-- Source EN PDF p.14, block 48 -->

Соответствует autoPara.blkMeasureMode в JSON.

<!-- Source EN PDF p.15, block 49 -->

| Имя | Описание |
|---|---|
| blkMeasureMode | CALIB_AWB_BLK_STAT_MODE_ALL_V201 либо CALIB_AWB_BLK_STAT_MODE_REALWP_V201. ALL_V201 суммирует все точки блоков 15×15 и используется по умолчанию; REALWP_V201 суммирует только белые точки. |

<!-- Source EN PDF p.15, block 50 -->

#### 2.2.11 Аппаратное обнаружение белых точек

<!-- Source EN PDF p.15, block 51 -->

![Рисунок английского исходника, PDF p.15, #51](/docs/rockchip-isp30-color-optimization/assets/en-p15-figure1.webp)

*Рисунок английского исходника, PDF p.15, #51.*

<!-- Source EN PDF p.15, block 52 -->

Рисунок: обнаружение белых точек AWB.

<!-- Source EN PDF p.15, block 53 -->

Как показано на схеме, принадлежность к белым точкам определяется в трёх пространствах.

<!-- Source EN PDF p.16, block 54 -->

| Имя | Описание |
|---|---|
| uvDetectionEnable | 0 или 1. 0: фильтрация небелых точек UV отключена; 1: включена, белые точки UV выбираются по условиям. |
| xyDetectionEnable | 0 или 1. 0: фильтрация небелых точек XY отключена; 1: включена, белые точки XY выбираются по условиям. |
| yuvDetectionEnable | 0 или 1. 0: фильтрация небелых точек YUV отключена; 1: включена, белые точки YUV выбираются по условиям. |

<!-- Source EN PDF p.16, block 55 -->

Все три параметра входят в autoPara. Если они равны 0, все точки окна статистики с допустимой яркостью считаются белыми. Это позволяет грубо оценить AWB, когда нет времени на калибровку.

<!-- Source EN PDF p.16, block 56 -->

##### 2.2.11.1 RGB2XY

<!-- Source EN PDF p.16, block 57 -->

Параметры преобразования RGB в XY автоматически создаются инструментом калибровки и соответствуют autoPara.rgb2TcsPara в JSON.

<!-- Source EN PDF p.16, block 58 -->

| Имя | Описание |
|---|---|
| pseudoLumWeight | Размещает белые точки разных источников по возможности на прямой. Формируется инструментом калибровки, диапазон 0~1; изменять не рекомендуется. |
| rotationMat | Матрица поворота: x характеризует изменение цветовой температуры чёрного тела, y — оттенок источников одинаковой температуры. Формируется калибровкой, диапазон [-3.99, 3.99]; изменять не рекомендуется. |

<!-- Source EN PDF p.16, block 59 -->

##### 2.2.11.2 Обнаружение белых точек XY

<!-- Source EN PDF p.16, block 60 -->

![Рисунок английского исходника, PDF p.16, #60](/docs/rockchip-isp30-color-optimization/assets/en-p16-figure1.webp)

*Рисунок английского исходника, PDF p.16, #60.*

<!-- Source EN PDF p.16, block 61 -->

Рисунок: область белых точек XY.

<!-- Source EN PDF p.17, block 62 -->

Область XY показана выше: точки внутри прямоугольника считаются белыми. Предусмотрены два размера области, её координаты: [x0,x1,y0,y1]. Область настраивается вручную инструментом калибровки и соответствует autoPara.lightSources.xyRegion (в исходнике здесь написано SON).

<!-- Source EN PDF p.17, block 64 -->

| Имя | Описание |
|---|---|
| normal | Диапазон белых точек среднего окна: [-8,7.99]. |
| big | Диапазон белых точек большого окна: [-8,7.99]. |

<!-- Source EN PDF p.17, block 65 -->

##### 2.2.11.3 Обнаружение белых точек UV

<!-- Source EN PDF p.17, block 66 -->

![Рисунок английского исходника, PDF p.17, #66](/docs/rockchip-isp30-color-optimization/assets/en-p17-figure1.webp)

*Рисунок английского исходника, PDF p.17, #66.*

<!-- Source EN PDF p.17, block 67 -->

Рисунок: область белых точек UV.

<!-- Source EN PDF p.17, block 68 -->

Область UV показана выше: точки внутри четырёхугольника считаются белыми. Соответствует autoPara.lightSources.uvRegion в JSON.

<!-- Source EN PDF p.17, block 69 -->

| Имя | Описание |
|---|---|
| u | Координаты U условий белых точек UV образуют замкнутый контур, например [u0,u1 u2,u3,u0]. Диапазон [0,255], дробная часть только 0 либо 0.5. Формируются ручной настройкой диапазона. |
| v | Координаты V условий белых точек UV образуют замкнутый контур, например [v0,v1 v2,v3,v0]. Диапазон [0,255], дробная часть только 0 либо 0.5. Формируются вручную в инструменте калибровки. |

<!-- Source EN PDF p.17, block 70 -->

##### 2.2.11.4 RGB2RYUV

<!-- Source EN PDF p.17, block 71 -->

Параметры преобразования RGB в повёрнутое пространство YUV соответствуют матрице autoPara.rgb2RotationYuvMat в JSON.

<!-- Source EN PDF p.17, block 72 -->

```text
rgb2RotationYuvMat=[u0,u1,u2,uoffset
v0,v1,v2,voffset
y0,y1,y2,yoffset]
```

<!-- Source EN PDF p.18, block 75 -->

| Имя | Описание |
|---|---|
| u0,u1,u2,v0,v1,v2,y0,y1,y2 | Диапазон [-1,1), точность 1/2^9; автоматически формируется инструментом калибровки. |
| uoffset,voffset,yoffset | Диапазон [-255,254], точность 1/2^4; автоматически формируется инструментом калибровки. |

<!-- Source EN PDF p.18, block 76 -->

##### 2.2.11.5 Обнаружение белых точек RYUV

<!-- Source EN PDF p.18, block 77 -->

Вычисляется разность яркости точки сцены (y0,u0,v0) и теоретической белой точки (y',u0,v0): diff = \|y0-y'\|. При diff < th точка считается белой, иначе — нет. Для разных положений по u можно задать разные th, как на ломаной dis-th.

<!-- Source EN PDF p.18, block 78 -->

![Рисунок английского исходника, PDF p.18, #78](/docs/rockchip-isp30-color-optimization/assets/en-p18-figure1.webp)

*Рисунок английского исходника, PDF p.18, #78.*

<!-- Source EN PDF p.18, block 79 -->

В инструменте калибровки по diff и u точек сцены (y0,u0,v0) настраивается ломаная u-th соответствующего источника для правильного определения белых точек и исключения небелых (в исходнике указано, что функция пока не реализована). Источник определяется методами XY/UV, поэтому YUV нельзя включать отдельно: требуется совместное использование с XY или UV.

<!-- Source EN PDF p.18, block 81 -->

Соответствует autoPara.lightSources.rtYuvRegion в JSON.

<!-- Source EN PDF p.19, block 82 -->

| Имя | Описание |
|---|---|
| lineVector | Параметр вычисления теоретической белой точки (y',u0,v0) из (y0,u0,v0). Компоненты [0,255], точность 1/(2^4). Формируется калибровкой; изменять не рекомендуется. |
| disP1P2 | Параметр вычисления теоретической белой точки (y',u0,v0) из (y0,u0,v0). Компоненты [0,5]. Формируется калибровкой; изменять не рекомендуется. |
| thcurve_u | Компоненты u ломаной u-th: целые [0,255]. Разность соседних u должна быть степенью 2. |
| thcure_th | Компоненты th ломаной u-th: [0,255], точность 1/(2^4). Ломаная u-th должна монотонно возрастать. |

<!-- Source EN PDF p.19, block 83 -->

##### 2.2.11.6 Добавление областей небелых точек

<!-- Source EN PDF p.19, block 84 -->

Обычно точки, одновременно попадающие в белые области XY, UV и YUV, считаются белыми. Некоторые небелые точки также удовлетворяют условиям и находятся в центре диапазона, поэтому исключить их трудно. Можно добавить небелую область в UV или XY: все попавшие туда точки считаются небелыми.

<!-- Source EN PDF p.19, block 85 -->

Максимум 7 областей небелых точек (исходник формулирует это как non-white dots).

<!-- Source EN PDF p.19, block 86 -->

Соответствует autoPara.extraWpRange в JSON.

<!-- Source EN PDF p.19, block 87 -->

![Рисунок английского исходника, PDF p.19, #87](/docs/rockchip-isp30-color-optimization/assets/en-p19-figure1.webp)

*Рисунок английского исходника, PDF p.19, #87.*

<!-- Source EN PDF p.20, block 88 -->

| Имя | Описание |
|---|---|
| domain | CALIB_AWB_EXTRA_RANGE_DOMAIN_UV либо CALIB_AWB_EXTRA_RANGE_DOMAIN_XY: диапазоны белых точек соответственно UV и XY. |
| mode | CALIB_AWB_EXCLUDE_WP_MODE либо CALIB_AWB_EXTTRA_LIGHT_SOURCES_MODE. Первый задаёт диапазон небелых точек, второй — белых точек дополнительного источника; ISP21 не поддерживает второй режим. |
| window | Конфигурация [x0,x1,y0,y1] согласно рисунку. При domain=0 диапазон [0,511] с 1 дробным битом; при domain=1 диапазон [-8192,8191] с 10 дробными битами. |

<!-- Source EN PDF p.20, block 89 -->

##### 2.2.11.7 Веса белых точек в зависимости от яркости

<!-- Source EN PDF p.20, block 90 -->

Для повышения точности lumalimit исключает слишком светлые/тёмные точки. Этот модуль развивает подход: присваивает им меньшие веса, а точкам подходящей яркости — большие. Веса можно динамически задавать по числу подходящих белых точек и освещённости сцены, как показано ниже.

<!-- Source EN PDF p.20, block 91 -->

![Рисунок английского исходника, PDF p.20, #91](/docs/rockchip-isp30-color-optimization/assets/en-p20-figure1.webp)

*Рисунок английского исходника, PDF p.20, #91.*

<!-- Source EN PDF p.20, block 92 -->

При большой доле точек подходящей яркости вес соответствующего интервала (например y=80–224) увеличивается, а веса тёмных и светлых областей уменьшаются.

<!-- Source EN PDF p.20, block 93 -->

Соответствует autoPara.wpDiffLumaWeight в JSON.

<!-- Source EN PDF p.21, block 94 -->

| Имя | Описание |
|---|---|
| enable | Переключатель функции: 0 отключает, 1 включает. |
| wpDiffWeiEnableTh | Для включения также необходимо выполнение порогового условия. |
| wpDiffWeiEnableTh.wpDiffWeiNoTh | Включается при числе белых точек выше порога; диапазон [0,1]. |
| wpDiffWeiEnableTh.wpDiffWeiLvValueTh | Включается при освещённости выше порога; диапазон [0-2555000]. |
| wpDiffwei_y | Границы гистограммы яркости белых точек: 9 точек задают 8 bin, диапазон [0,255]. Оригинал не рекомендует менять настройку и указывает разности соседних компонентов как степени 2. |
| perfectBinConf | Определяет bin высокой достоверности, то есть подходящую яркость. Каждый компонент соответствует bin: 0 — низкая, 1 — высокая достоверность белой точки. |
| wpDiffWeiLvTh | Два компонента соответствуют уровням освещённости wpDiffWeiLvTh0 и wpDiffWeiLvTh1; диапазон [0-2555000]. |
| wpDiffWeightLvSet | Задаёт разные кривые для долей достоверных белых точек при разных уровнях освещённости. Текущее значение получается линейной интерполяцией кривых. |
| wpDiffWeightLvSet_len | Число уровней освещённости. |
| wpDiffWeightLvSet.LvValue | Значение освещённости. |
| wpDiffWeightLvSet.ratioSet | При освещённости wpDiffWeightLvSet.LvValue можно задать разные кривые для разных долей достоверных белых точек. |
| wpDiffWeightLvSet.ratioSet_len | Число белых точек высокой достоверности (формулировка оригинала). |
| wpDiffWeightLvSet.ratioSet.ratioValue | Доля белых точек высокой достоверности. |
| wpDiffWeightLvSet.ratioSet.weight | Веса яркости при освещённости wpDiffWeightLvSet.LvValue и доле достоверных точек wpDiffWeightLvSet.ratioSet.ratioValue. Каждый компонент соответствует bin, диапазон [0,1]. |

<!-- Source EN PDF p.22, block 96 -->

##### 2.2.11.8 Веса блоков

<!-- Source EN PDF p.22, block 97 -->

Для белых точек разных блоков можно задавать разные веса по требованиям приложения; без особой необходимости это не рекомендуется.

<!-- Source EN PDF p.22, block 98 -->

| Имя | Описание |
|---|---|
| wpDiffBlkWeiEnable | Переключатель функции: 0 отключает, 1 включает. |
| wpDiffBlkWeight | 15×15 блоков, вес каждого — целое [0-63]. |

<!-- Source EN PDF p.22, block 99 -->

#### 2.2.12 Стратегия AWB

<!-- Source EN PDF p.22, block 100 -->

##### 2.2.12.1 Вычисление WBGain по областям

<!-- Source EN PDF p.22, block 101 -->

![Рисунок английского исходника, PDF p.22, #101](/docs/rockchip-isp30-color-optimization/assets/en-p22-figure1.webp)

*Рисунок английского исходника, PDF p.22, #101.*

<!-- Source EN PDF p.22, block 102 -->

Рисунок: вычисление WBGain по областям AWB.

<!-- Source EN PDF p.23, block 103 -->

Пространство «освещённость–число белых точек» делится на области с разными методами расчёта усиления. Определение освещённости: если при усилении экспозиции 1x и времени интеграции 1ms средняя яркость сцены равна 255 (максимум), освещённость равна 255000. Большее значение означает более светлую среду.

<!-- Source EN PDF p.23, block 104 -->

###### 2.2.12.1.1 (1) Параметры разделения

<!-- Source EN PDF p.23, block 105 -->

Соответствует autoExtPara.division в JSON.

<!-- Source EN PDF p.23, block 106 -->

| Имя | Описание |
|---|---|
| lumaValThLow | Порог освещённости LV_THL1 на рисунке, диапазон 0-255000. |
| lumaValThLow2 | Порог освещённости LV_THL2 на рисунке, диапазон 0-255000. |
| lumaValThHigh | Порог освещённости LV_THH1 на рисунке, диапазон 0-255000. |
| lumaValThHigh2 | Порог освещённости LV_THH2 на рисунке, диапазон 0-255000. |
| wpNumTh | Для разных уровней освещённости задаются WP_THL и WP_THH; текущие пороги получаются линейной интерполяцией. |
| wpNumTh.lumaValue | Освещённость в диапазоне 0-255000. |
| wpNumTh.low | Порог числа белых точек WP_THL, диапазон 0-100000. Фактическое число сравнивается с WP_THL/100000*totalPixe; totalPixel = wight * height /ds_w/ds_h. wight и height — ширина и высота, ds_w и ds_h — кратности уменьшения по горизонтали и вертикали. Написания totalPixe/wight сохранены. |
| wpNumTh.high | Порог числа белых точек WP_THH, диапазон 0-100000. Фактическое число сравнивается с WP_THH/100000*totalPixel. |

<!-- Source EN PDF p.23, block 107 -->

###### 2.2.12.1.2 (2) Параметры WBGain стратегии

<!-- Source EN PDF p.23, block 108 -->

По указанным порогам пространство освещённости и числа белых точек делится на области. Методы расчёта:

<!-- Source EN PDF p.23, block 109 -->

① Wbgain в WPType3 зависит от статистического усиления источников StaGain_i, усиления светлой среды DayGain_i и тёмной NightGain. Вес StaGain_i — staWeigthSet, DayGain_i — 100-staWeigthSet, NightGain — tempWeigth; подробнее ниже.

<!-- Source EN PDF p.23, block 110 -->

② WPType2 — переходная область, смешивающая wbgain WPType3 и WPType1.

<!-- Source EN PDF p.24, block 111 -->

③ Wbgain в WPType1:

<!-- Source EN PDF p.24, block 112 -->

Для первого кадра, в зависимости от освещённости, используется фиксированный NightGain/DayGain либо WBGain одноцветного алгоритма. Иначе применяется взвешенный wbgain предыдущих кадров.

<!-- Source EN PDF p.24, block 113 -->

Соответствующие параметры JSON:

<!-- Source EN PDF p.24, block 114 -->

① DayGain

<!-- Source EN PDF p.24, block 115 -->

| Имя | Описание |
|---|---|
| defaultDayGainLow | Рекомендуемый WBGAIN при особенно ярком дневном свете: [0.5-7.9]. |
| defaultDayGainHigh | Рекомендуемый WBGAIN при обычном дневном свете: [0.5-7.9]. |
| dayGainLvThSet | dayGainLvThSet_THL и dayGainLvThSet_THH соответствуют defaultDayGainLow и defaultDayGainHigh. Настройки могут различаться по источникам; диапазон [0-255000]. |
| staWeight | Вес StaGain_i в WPType3. Веса разных яркостей соответствуют LvMatrix JSON; вес DayGain_i равен 100-staWeigthSet. Настройки зависят от источника. Обычно лучший вес StaGain — 100. При красноватом небе задайте defaultDayGainLow стандартным wbgain d65, defaultDayGainHigh — d50 и уменьшите staWeigth при соответствующей яркости. Диапазон [0-100]. |

<!-- Source EN PDF p.24, block 116 -->

Линейная интерполяция по освещённости, dayGainLvThSet, defaultDayGainLow и defaultDayGainHigh даёт DayGain_i каждого источника; веса источников, описанные далее, формируют DayGain для WPType1.

<!-- Source EN PDF p.24, block 117 -->

② NightGain

<!-- Source EN PDF p.24, block 118 -->

| Имя | Описание |
|---|---|
| defaultNightGain | Описанный NightGain: рекомендуемый wbgain при низкой освещённости, [0.5-7.9]. |
| defaultNightGainWeight | Вес NightGain при вычислении wbgain в WPType3. Веса для разных яркостей соответствуют lumaValueMatrix JSON; диапазон 0-100. |

<!-- Source EN PDF p.24, block 119 -->

③ SingleColorGain (singleColorProcess)

<!-- Source EN PDF p.25, block 120 -->

Для баланса белого больших однотонных областей по сцене выбираются цвет и WBGain из заданных наборов цветов и источников. Стандартная калибровка распознаёт красный, зелёный, синий, жёлтый и фиолетовый. Можно менять colorBlock и lsUsedForEstimation по приложению. Инструмент функцию не поддерживает; соответствует autoExtPara.singleColorGain в JSON.

<!-- Source EN PDF p.25, block 121 -->

| Имя | Описание |
|---|---|
| enable | Переключатель функции: 0 отключает, 1 включает. |
| colorBlock | Набор выбираемых цветов, формируемый инструментом. |
| colorBlock_len | Общее число цветов в colorBlock. |
| colorBlock.index | Индекс цвета обозначает поле, использованное при калибровке; изменение не влияет на результат. Диапазон 1-24; инструмент выбирает 13, 14, 15, 16, 5, 10. |
| colorBlock.meanC | Средняя цветность цвета в LCH. |
| colorBlock.meanH | Средний тон цвета в LCH. |
| lsUsedForEstimation | Набор выбираемых источников, формируемый инструментом. |
| lsUsedForEstimation_len | Общее число источников в lsUsedForEstimation. |
| lsUsedForEstimation.name | Имя источника. |
| lsUsedForEstimation.RGain | Усиление баланса белого красного канала источника, дробное, больше 0. |
| lsUsedForEstimation.BGain | Усиление баланса белого синего канала источника, дробное, больше 0. |
| alpha | Вес H пространства LCH. Можно оставить значение по умолчанию; диапазон [0.0-1.0]. |

<!-- Source EN PDF p.25, block 122 -->

④ Если предыдущие кадры имеют усиление баланса белого, их взвешенный wbgain используется для WpType3 (имя области сохранено из исходника).

<!-- Source EN PDF p.26, block 123 -->

| Имя | Описание |
|---|---|
| weightForNightGainCalc_len | Число предыдущих кадров weightForNightGainCalc_len для взвешивания; произвольное целое. |
| weightForNightGainCalc | Веса предыдущих кадров. Элемент 0 соответствует самому раннему кадру, последний — новейшему. Диапазон [0-100]. |

<!-- Source EN PDF p.26, block 124 -->

###### 2.2.12.1.3 (3) Параметры расчёта весов источников

<!-- Source EN PDF p.26, block 125 -->

Параметры расчёта вероятности источников в WpType3.

<!-- Source EN PDF p.26, block 126 -->

![Рисунок английского исходника, PDF p.26, #126](/docs/rockchip-isp30-color-optimization/assets/en-p26-figure1.webp)

*Рисунок английского исходника, PDF p.26, #126.*

```text
Prob_i = probLV_i * probDis_i * probWP_i
```

<!-- Source EN PDF p.26, block 127 -->

![Рисунок английского исходника, PDF p.26, #127](/docs/rockchip-isp30-color-optimization/assets/en-p26-figure2.webp)

*Рисунок английского исходника, PDF p.26, #127.*

```text
probDis_i
```

<!-- Source EN PDF p.26, block 128 -->

① Параметры вероятности по расстоянию.

<!-- Source EN PDF p.26, block 129 -->

Вычисляется евклидово расстояние gain_dis между wbgain предыдущего кадра и эталоном каждого источника; вероятность определяется по ломаной ниже.

<!-- Source EN PDF p.26, block 130 -->

![Рисунок английского исходника, PDF p.26, #130](/docs/rockchip-isp30-color-optimization/assets/en-p26-figure3.webp)

*Рисунок английского исходника, PDF p.26, #130.*

<!-- Source EN PDF p.26, block 131 -->

Соответствует autoExtPara.probCalcDis в JSON.

<!-- Source EN PDF p.26, block 132 -->

| Имя | Описание |
|---|---|
| proDis_THL | Порог расстояния disTHL на рисунке, [0-4]. |
| proDis_THH | Порог расстояния disTHH на рисунке, [0-4]. |

<!-- Source EN PDF p.26, block 133 -->

![Рисунок английского исходника, PDF p.26, #133](/docs/rockchip-isp30-color-optimization/assets/en-p26-figure4.webp)

*Рисунок английского исходника, PDF p.26, #133.*

```text
probLV_i
```

<!-- Source EN PDF p.26, block 134 -->

② Параметры вероятности по яркости сцены.

<!-- Source EN PDF p.26, block 135 -->

Вероятность уличного источника pout вычисляется по кривой яркость–pout на рисунке 4-14.

<!-- Source EN PDF p.26, block 136 -->

Вероятность источника в помещении pin = 1-pout.

<!-- Source EN PDF p.26, block 137 -->

Для источников без строгого разделения, например PD50 = max(pout, pin).

<!-- Source EN PDF p.27, block 138 -->

![Рисунок английского исходника, PDF p.27, #138](/docs/rockchip-isp30-color-optimization/assets/en-p27-figure1.webp)

*Рисунок английского исходника, PDF p.27, #138.*

<!-- Source EN PDF p.27, block 139 -->

Соответствующие параметры JSON приведены ниже.

<!-- Source EN PDF p.27, block 140 -->

| Имя | Описание |
|---|---|
| autoExtPara.probCalcLv.outdoorLumaValThLow | Порог освещённости outdoorTHL, 0-255000. |
| autoExtPara.probCalcLv.outdoorLumaValThHigh | Порог освещённости outdoorTHH, 0-255000. |
| autoPara.lightSources.doorType | Тип источника, задаваемый индивидуально: 1 — помещение; 2 — промежуточный; 3 — улица. |

<!-- Source EN PDF p.27, block 141 -->

![Рисунок английского исходника, PDF p.27, #141](/docs/rockchip-isp30-color-optimization/assets/en-p27-figure2.webp)

*Рисунок английского исходника, PDF p.27, #141.*

```text
probWP_i
```

<!-- Source EN PDF p.27, block 142 -->

③ Параметры вероятности по числу белых точек сцены.

<!-- Source EN PDF p.27, block 143 -->

Соответствует autoExtPara.probCalcWp в JSON.

<!-- Source EN PDF p.27, block 144 -->

| Имя | Описание |
|---|---|
| wpNumPercTh | Если число белых точек источника меньше wpNumPercTh*totalPixel, а доля среди точек всех источников меньше wpNumPercTh2, вероятность по числу точек равна 0. totalPixel = wight * height /ds_w/ds_h; wight и height — ширина и высота, ds_w и ds_h — кратности уменьшения. Диапазон 0-1. Знаки умножения восстановлены по странице оригинала. |
| wpNumPercTh2 | См. выше. |

<!-- Source EN PDF p.28, block 145 -->

#### 2.2.13 Хроматическая адаптация WBGain

<!-- Source EN PDF p.28, block 146 -->

Пока не рекомендуется; соответствует autoExtPara.chrAdpttAdj в JSON.

<!-- Source EN PDF p.28, block 147 -->

| Имя | Описание |
|---|---|
| enable | Приближает цветовой облик исправленного изображения к человеческому восприятию. 0 отключает, 1 включает. |
| laCalcFactor | Коэффициент хроматической адаптации при разной яркости, по умолчанию 40. |
| targetGain | Целевой источник задаётся wbgain; цветовой облик приводится к этому источнику. Диапазон 0-4, по умолчанию усиление баланса белого d50. |

<!-- Source EN PDF p.28, block 148 -->

#### 2.2.14 Ограничение диапазона WBGain

<!-- Source EN PDF p.28, block 149 -->

![Рисунок английского исходника, PDF p.28, #149](/docs/rockchip-isp30-color-optimization/assets/en-p28-figure1.webp)

*Рисунок английского исходника, PDF p.28, #149.*

<!-- Source EN PDF p.28, block 150 -->

Ограничивает усиление баланса белого областью внутри красной линии на рисунке выше. По горизонтали отложена относительная цветовая температура, по вертикали — индекс цветопередачи; оба являются характеристиками источника света. Соответствует структуре autoExtPara.wbGainClip в JSON.

<!-- Source EN PDF p.29, block 151 -->

| Имя | Описание |
|---|---|
| enable | Ограничение диапазона цветовой температуры: 0 отключает, 1 включает. |
| cct | Координаты CCT точек верхней и нижней границ области; обе границы используют одинаковые отсчёты CCT, диапазон [1000-10000]. |
| cri_bound_up | Точки нижней границы; условие cri0>=-cri_bound_up, диапазон от -1 до 1. |
| cri_bound_low | Компоненты cri верхней границы; условие cri0<=cri_bound_low, диапазон от -1 до 1. |
| cct_len/cri_bound_up_len/cri_bound_low_len | cct_len, cri_bound_up_len и cri_bound_low_len — длины cct, cri_bound_up и cri_bound_low; все три должны совпадать. |

<!-- Source EN PDF p.29, block 152 -->

Кроме того, можно ограничить минимальную цветовую температуру наружного освещения; соответствует структуре autoExtPara.wbGainDaylightClip в JSON.

<!-- Source EN PDF p.29, block 153 -->

| Имя | Описание |
|---|---|
| enable | Ограничение минимальной наружной цветовой температуры: 0 отключает, 1 включает. |
| outdoor_cct_min | Минимальная наружная цветовая температура; диапазон не ограничен. |

<!-- Source EN PDF p.29, block 154 -->

Если wbGainClip.eanble = 1, а сцена имеет координаты (cct0, cri0), при выходе cct0 за левую (правую) границу выходное cct0 принудительно устанавливается на соответствующую границу. Если cri0`<-cri_bound_up, выход равен cri0=-cri_bound_up; если cri0 >`cri_bound_low, выход равен cri0=cri_bound_low.

<!-- Source EN PDF p.29, block 155 -->

Если wbGainDaylightClip.enable= 1 и сцена наружная, при cct0 >outdoor_cct_min выход равен cct0=outdoor_cct_min.

<!-- Source EN PDF p.29, block 156 -->

#### 2.2.15 Коррекция оттенка WBGain

<!-- Source EN PDF p.29, block 157 -->

Соответствует структуре autoExtPara.wbGainAdjust в JSON.

<!-- Source EN PDF p.30, block 158 -->

| Имя | Описание |
|---|---|
| enable | Коррекция оттенка: 0 отключает, 1 включает. |
| lutAll | Для разных уровней освещённости можно задать разные таблицы выходной цветовой температуры. |
| lutAll_len | Число таблиц цветовой температуры. |
| lutAll.lumaValue | Освещённость, диапазон 0-255000. |
| lutAll.ct_grid_num | Число отсчётов цветовой температуры входной таблицы, без ограничения. |
| lutAll.ct_in_range | Диапазон цветовой температуры входной таблицы, без ограничения. |
| lutAll.cri_grid_num | Число отсчётов индекса цветопередачи входной таблицы, без ограничения. |
| lutAll.cri_in_range | Диапазон индекса цветопередачи входной таблицы, без ограничения. |
| lutAll.ct_out | На интерфейсе ниже ct точек растёт слева направо (от холодного к тёплому), диапазон 0-255000. |
| lutAll.cri_out | На интерфейсе ниже CRI точек растёт снизу вверх (от пурпурного к зелёному), от отрицательного к положительному, без ограничения. |
| lutAll.ct_in_range_len/ lutAll.cri_in_range_len/lutAll.cri_out_len/lutAll.cri_out | Число точек двумерной сетки ниже; длины равны lutAll.ct_grid_num*lutAll.cri_grid_num. |

<!-- Source EN PDF p.30, block 159 -->

Текущая JSON-версия инструмента не поддерживает эту функцию коррекции.

<!-- Source EN PDF p.30, block 160 -->

Без коррекции цветовой температуры двумерная сетка ct_out и cri_out имеет вид ниже. Прямоугольник, заданный ct_in_range и cri_in_range, дискретизируется по горизонтали и вертикали с ct_grid_num и cri_grid_num соответственно; отсчёты соответствуют точкам рисунка. ct_out хранит координаты ct всех точек, а cri_out — их вертикальные координаты.

<!-- Source EN PDF p.31, block 161 -->

![Рисунок английского исходника, PDF p.31, #161](/docs/rockchip-isp30-color-optimization/assets/en-p31-figure1.webp)

*Рисунок английского исходника, PDF p.31, #161.*

<!-- Source EN PDF p.31, block 162 -->

Коррекция общего цветового стиля:

<!-- Source EN PDF p.31, block 163 -->

(1) Чтобы сделать теплее оттенок при 2000k, выберите CT Line Only и настройте таблицу как показано ниже: наведите мышь на любую точку cct=2000 и перетащите вправо. После применения все входные значения 2000k–2391k преобразуются в 2391k.

<!-- Source EN PDF p.31, block 164 -->

![Рисунок английского исходника, PDF p.31, #164](/docs/rockchip-isp30-color-optimization/assets/en-p31-figure2.webp)

*Рисунок английского исходника, PDF p.31, #164.*

<!-- Source EN PDF p.31, block 165 -->

(2) Чтобы сделать все оттенки холоднее, выберите CT Line Only и настройте таблицу как показано ниже: наведите мышь на точки разных CCT и перетаскивайте влево, пока все оттенки не сместятся влево.

<!-- Source EN PDF p.32, block 166 -->

![Рисунок английского исходника, PDF p.32, #166](/docs/rockchip-isp30-color-optimization/assets/en-p32-figure1.webp)

*Рисунок английского исходника, PDF p.32, #166.*

<!-- Source EN PDF p.32, block 167 -->

(3) Чтобы придать пурпурный оттенок всем значениям CRI 0.5, выберите CRILine ONLY и настройте таблицу как показано ниже: наведите мышь на любую точку CRI=0.5 и перетащите вниз. Перетаскивание вверх даёт зеленоватый оттенок.

<!-- Source EN PDF p.32, block 168 -->

![Рисунок английского исходника, PDF p.32, #168](/docs/rockchip-isp30-color-optimization/assets/en-p32-figure2.webp)

*Рисунок английского исходника, PDF p.32, #168.*

<!-- Source EN PDF p.32, block 169 -->

Результаты коррекции оттенка показаны ниже: в центре оригинал, сверху, снизу, слева и справа соответственно зелёный, пурпурный, синий и красный оттенки.

<!-- Source EN PDF p.33, block 170 -->

![Рисунок английского исходника, PDF p.33, #170](/docs/rockchip-isp30-color-optimization/assets/en-p33-figure1.webp)

*Рисунок английского исходника, PDF p.33, #170.*

<!-- Source EN PDF p.33, block 171 -->

Двумерная таблица также позволяет локально корректировать wbgain, не затрагивая другие сцены. Выберите свободный режим для перемещения в любом направлении; перемещение четырёх вершин соответствующего прямоугольника изменяет выходной wbgain.

<!-- Source EN PDF p.33, block 172 -->

#### 2.2.16 Смещение wbGain

<!-- Source EN PDF p.33, block 173 -->

Соответствует структуре autoExtPara.wbGainOffset в JSON.

<!-- Source EN PDF p.33, block 174 -->

| Имя | Описание |
|---|---|
| enable | Переключатель: 0 отключает, 1 включает. |
| offset | Смещения каналов R, GR, GB, B. Допустимость определяется суммой wbgain+offset: [0,4] для ISP21, [0,8] для остальных. |

<!-- Source EN PDF p.33, block 175 -->

#### 2.2.17 Настройка датчика remosaic

<!-- Source EN PDF p.33, block 176 -->

При преобразовании raw другого формата в Bayer raw интерполяцией сначала необходимо применить wbgain, после чего обратное преобразование wbgain не выполняется. Эта настройка адаптирует данные к текущему алгоритму AWB и соответствует структуре autoExtPara.remosaicCfg в JSON.

<!-- Source EN PDF p.34, block 177 -->

| Имя | Описание |
|---|---|
| enable | Переключатель: 0 отключает, 1 включает. Для датчика с Bayer включение не требуется. |
| sensorWbGain | wbgain, применяемый при интерполяции, для R, GR, GB, B. Диапазон см. в документации датчика. |
| applyInvWbGainEnable | Обратное применение wbgain перед статистикой raw AWB, то есть деление на sensorWbGain. 0 отключает, 1 включает. |

<!-- Source EN PDF p.34, block 178 -->

#### 2.2.18 Сглаживание WBGain

<!-- Source EN PDF p.34, block 179 -->

Вычисляется вес усиления баланса белого предыдущего кадра wbGainDampFactor. Взвешивание wbgain предыдущего и текущего кадров сглаживает изменение. Увеличение dFMin и dFMax повышает стабильность, но замедляет сходимость; уменьшение ускоряет сходимость, однако может вызвать скачки wbgain.

<!-- Source EN PDF p.34, block 180 -->

Логика вычисления wbGainDampFactor: при небольшом изменении освещённости wbGainDampFactor стабилизируется на dFMax; при резком изменении приближается к dFMin. Вес текущего кадра увеличивается, чтобы wbgain быстрее следовал изменениям среды и ускорял сходимость. Код приведён ниже:

<!-- Source EN PDF p.34, block 181 -->

```text
if (varianceLuma > LvVarTh) {
*wbGainDampFactor -= dFStep;
}
else {
*wbGainDampFactor += dFStep;
}
if (*wbGainDampFactor < dFMin) {
*wbGainDampFactor = dFMin;
}
else if (*wbGainDampFactor > dFMax) {
*wbGainDampFactor = dFMax;
}
```

<!-- Source EN PDF p.34, block 193 -->

Соответствует структуре autoExtPara.dampFactor в JSON.

<!-- Source EN PDF p.35, block 194 -->

| Имя | Описание |
|---|---|
| dFStep | Шаг изменения wbGainDampFactor, 0-1. |
| dFMin | Минимум wbGainDampFactor, 0-1. |
| dFMax | Максимум wbGainDampFactor, 0-1. |
| LvIIRsize | Число кадров записи освещённости, 0-255. |
| LvVarTh | Порог дисперсии освещённости для изменения wbGainDampFactor, 0-255000. |

<!-- Source EN PDF p.35, block 195 -->

#### 2.2.19 Прочее

<!-- Source EN PDF p.35, block 196 -->

##### 2.2.19.1 tolerance

<!-- Source EN PDF p.35, block 197 -->

Управляет обновлением wbgain. Для разных уровней освещённости lumaValue задаются разные пороги toleranceValue. Если средняя разность усилений баланса белого по всем каналам за несколько кадров, вычисленная стратегией AWB, меньше порога, используется wbgain предыдущего кадра. Число кадров задаёт weightForNightGainCalc_len. Соответствует структуре autoExtPara.tolerance в JSON.

<!-- Source EN PDF p.35, block 198 -->

| Имя | Описание |
|---|---|
| lumaValue | Освещённость [0-255000]; настройка по lumaValueMatrix ниже. |
| toleranceValue | Порог [0-1]. |
| lumaValue_len/toleranceValue_len | Число соответствующих конфигураций; длины равны, диапазон не ограничен. |

<!-- Source EN PDF p.35, block 199 -->

##### 2.2.19.2 runInterval

<!-- Source EN PDF p.35, block 200 -->

Задаёт интервал выполнения автоматического баланса белого в кадрах. Для разных уровней освещённости lumaValue можно задавать разные intervalValue. Соответствует структуре autoExtPara.runInterval в JSON.

<!-- Source EN PDF p.36, block 201 -->

| Имя | Описание |
|---|---|
| lumaValue | Освещённость [0-255000]; настройка по lumaValueMatrix ниже. |
| intervalValue | Число кадров [0-255]. |
| lumaValue_len/intervalValue_len | Число соответствующих конфигураций; длины равны, диапазон не ограничен. |

<!-- Source EN PDF p.36, block 202 -->

##### 2.2.19.3 lumaValueMatrix

<!-- Source EN PDF p.36, block 203 -->

Соответствует массиву autoExtPara.lumaValueMatrix в JSON.

<!-- Source EN PDF p.36, block 204 -->

| Имя | Описание |
|---|---|
| lumaValueMatrix | Освещённость разделена на 15 уровней; начало каждого уровня в диапазоне 0-300000. |

<!-- Source EN PDF p.36, block 205 -->

##### 2.2.19.4 Определение сходимости баланса белого

<!-- Source EN PDF p.36, block 206 -->

Соответствует структуре autoExtPara.converged в JSON.

<!-- Source EN PDF p.36, block 207 -->

| Имя | Описание |
|---|---|
| varThforUnDamp | Порог сходимости. AWB считается сошедшимся, если средняя разность усилений всех каналов за несколько кадров меньше varThforUnDamp до сглаживания и меньше varThforDamp после него. Число кадров задаётся weightForNightGainCalc_len. Диапазон 0.0-1, рекомендуется 0.06. |
| varThforDamp | Смысл и диапазон как выше; рекомендуется 0.03. |

<!-- Source EN PDF p.36, block 208 -->

##### 2.2.19.5 Параметры выбора белых точек среднего, большого и дополнительного окон

<!-- Source EN PDF p.36, block 209 -->

Соответствует узлу autoExtPara.xyRegionStableSelection в JSON.

<!-- Source EN PDF p.37, block 210 -->

| Имя | Описание |
|---|---|
| enable | Включает стабилизацию выбора среднего, большого и дополнительного окон белых точек. |
| xyTypeListSize | xyRegionSize и LvVarTh стабилизируют выбор окна. Используется окно с большинством голосов за xyTypeListSize кадров. Если дисперсия освещённости за LvIIRsize кадров (см. сглаживание WBGain) меньше varianceLumaTh, выбор не обновляется и сохраняется предыдущее окно. Диапазон 0-1000. |
| varianceLumaTh | Описание см. выше; диапазон 0-1000. |
| wpNumTh | Задаёт пороги для разных уровней освещённости; текущий порог интерполируется линейно. |
| wpNumTh.lumaValue | Освещённость, 0-255000. |
| wpNumTh.forBigType | Число белых точек сравнивается с forBigType/100000*totalPixel; диапазон 0-100000. |
| wpNumTh.forExtraType | Фактическое число белых точек сравнивается с forExtraType/100000*totalPixel; диапазон 0-100000. |

<!-- Source EN PDF p.37, block 211 -->

При xyRegionSize = 0 или varianceLumaTh= 0 для каждого кадра применяется результат выбора окна по информации текущего кадра.

<!-- Source EN PDF p.37, block 212 -->

```text
if(number of white dots in the middle frame> forBigType/100000*totalPixel){
Then the white point for calculating wbgain comes from the middle box
}else{
The white point for calculating wbgain comes from the large box
if(The number of white dots in the large box<=forExtraType/100000*totalPixel && The total number of white dots in the accessory white dot box > 0){
The white point for calculating wbgain comes from the additional white point box}
}
```

<!-- Source EN PDF p.37, block 219 -->

Примечания:

<!-- Source EN PDF p.37, block 220 -->

(1) Когда белые точки для вычисления wbgain берутся из дополнительного окна, параметры раздела «Вычисление WBGain стратегией разбиения» не действуют.

<!-- Source EN PDF p.38, block 221 -->

### 2.3 Калибровка

<!-- Source EN PDF p.38, block 222 -->

#### 2.3.1 Основы калибровки AWB

<!-- Source EN PDF p.38, block 223 -->

В основном калибруются условия белой точки Raw в пространствах XY, UV и YUV, параметры алгоритма одноцветной сцены и усиление баланса белого при стандартных источниках света.

<!-- Source EN PDF p.38, block 224 -->

#### 2.3.2 Требования к raw-изображениям для калибровки AWB

<!-- Source EN PDF p.38, block 225 -->

Для захвата RAW-изображений подготовьте следующие условия:

<!-- Source EN PDF p.38, block 226 -->

① Оборудование: 24-полевая цветовая мишень X-rite и световой бокс.

<!-- Source EN PDF p.38, block 227 -->

② Настройте экспозицию так, чтобы максимальное значение самого яркого белого поля мишени находилось в диапазоне [150-240]; в этом диапазоне предпочтительна большая яркость.

<!-- Source EN PDF p.38, block 229 -->

③ Мишень должна занимать более 1/9 изображения.

<!-- Source EN PDF p.38, block 230 -->

Последовательно снимите 24-полевую мишень X-rite при источниках A, CWF, D50, D65, D75, HZ и TL84. Пример демозаики приведён ниже:

<!-- Source EN PDF p.38, block 231 -->

![Рисунок английского исходника, PDF p.38, #231](/docs/rockchip-isp30-color-optimization/assets/en-p38-figure1.webp)

*Рисунок английского исходника, PDF p.38, #231.*

<!-- Source EN PDF p.38, block 232 -->

#### 2.3.3 Интерфейс инструмента калибровки AWB

<!-- Source EN PDF p.38, block 233 -->

(1) Главный интерфейс AWB.

<!-- Source EN PDF p.39, block 234 -->

![Рисунок английского исходника, PDF p.39, #234](/docs/rockchip-isp30-color-optimization/assets/en-p39-figure1.webp)

*Рисунок английского исходника, PDF p.39, #234.*

<!-- Source EN PDF p.39, block 235 -->

(2) При калибровке в основном настраиваются границы белых точек в UV и XY и значение TH в YUV.

<!-- Source EN PDF p.39, block 236 -->

![Рисунок английского исходника, PDF p.39, #236](/assets/localized/figures/en/014c46032e77018a6696.webp)

*Рисунок английского исходника, PDF p.39, #236.*

<!-- Source EN PDF p.40, block 237 -->

![Рисунок английского исходника, PDF p.40, #237](/docs/rockchip-isp30-color-optimization/assets/en-p40-figure1.webp)

*Рисунок английского исходника, PDF p.40, #237.*

<!-- Source EN PDF p.40, block 238 -->

Настройка диапазона белых точек в UV и XY: a) перетаскивайте мышью углы области условий белой точки, изменяя положение и диапазон; b) перетаскивание в пустой области перемещает весь диапазон; c) колесо мыши изменяет масштаб.

<!-- Source EN PDF p.40, block 239 -->

(3) Панель Exclude WPC Range позволяет добавлять диапазоны небелых точек и белых точек дополнительного освещения.

<!-- Source EN PDF p.40, block 240 -->

(4) Кнопка AWB Simulaton в главном интерфейсе AWB открывает окно ниже. AWB Simulaton обнаруживает белые точки в raw-изображениях и подсчитывает их усиления и количество.

<!-- Source EN PDF p.40, block 241 -->

![Рисунок английского исходника, PDF p.40, #241](/docs/rockchip-isp30-color-optimization/assets/en-p40-figure2.webp)

*Рисунок английского исходника, PDF p.40, #241.*

<!-- Source EN PDF p.41, block 242 -->

① После загрузки Raw через LoadImage выводится информация о белых точках, как показано ниже. Точки разных источников света отмечаются разными цветами. Число точек среднего и большого окон и значения RGain и BGain отображаются в полях Detected WP Number, RGain и BGain.

<!-- Source EN PDF p.41, block 243 -->

![Рисунок английского исходника, PDF p.41, #243](/docs/rockchip-isp30-color-optimization/assets/en-p41-figure1.webp)

*Рисунок английского исходника, PDF p.41, #243.*

<!-- Source EN PDF p.41, block 244 -->

② Щелчок в любом месте изображения (чёрная стрелка ниже) отображает точку в интерфейсах условий UV и XY маленькими чёрными квадратами, позволяя проверить попадание в диапазон белых точек. Одновременно выводятся R G B U V X Y RGain BGain (красная рамка), а также you, th и расстояние отклонения от стандартной белой точки после отображения в YUV для каждого источника (три столбца зелёной рамки; в оригинале написано you).

<!-- Source EN PDF p.41, block 245 -->

![Рисунок английского исходника, PDF p.41, #245](/docs/rockchip-isp30-color-optimization/assets/en-p41-figure2.webp)

*Рисунок английского исходника, PDF p.41, #245.*

<!-- Source EN PDF p.42, block 246 -->

![Рисунок английского исходника, PDF p.42, #246](/docs/rockchip-isp30-color-optimization/assets/en-p42-figure1.webp)

*Рисунок английского исходника, PDF p.42, #246.*

<!-- Source EN PDF p.42, block 247 -->

#### 2.3.4 Этапы калибровки AWB

<!-- Source EN PDF p.42, block 248 -->

(1) До калибровки AWB необходимо завершить калибровку BLC и LSC.

<!-- Source EN PDF p.42, block 249 -->

(2) Нажмите Load Raw Files и импортируйте raw-изображения для A, CWF, D50, D65, D75, HZ и TL84; рекомендуется калибровка по этим семи источникам.

<!-- Source EN PDF p.42, block 250 -->

(3) Нажмите Find Chart для распознавания мишени.

<!-- Source EN PDF p.42, block 251 -->

![Рисунок английского исходника, PDF p.42, #251](/docs/rockchip-isp30-color-optimization/assets/en-p42-figure2.webp)

*Рисунок английского исходника, PDF p.42, #251.*

<!-- Source EN PDF p.42, block 252 -->

① Последовательно нажмите Block 1, Block 6, Block 19, затем Block 20.

<!-- Source EN PDF p.42, block 253 -->

② Нажмите FindChart для пакетного распознавания полей мишени при всех источниках, как показано ниже; отображается результат обнаружения белых точек последнего источника.

<!-- Source EN PDF p.43, block 254 -->

![Рисунок английского исходника, PDF p.43, #254](/docs/rockchip-isp30-color-optimization/assets/en-p43-figure1.webp)

*Рисунок английского исходника, PDF p.43, #254.*

<!-- Source EN PDF p.43, block 255 -->

③ Выбирайте другие источники в раскрывающемся списке и проверяйте распознавание полей. В примере только последнее поле TL84 немного смещено вправо. Повторно обнаружьте его отдельно: выберите Find chart one by one в соответствующем режиме и повторяйте шаги 1 и 2, пока поля TL84 не будут определены правильно, как показано ниже.

<!-- Source EN PDF p.43, block 256 -->

![Рисунок английского исходника, PDF p.43, #256](/docs/rockchip-isp30-color-optimization/assets/en-p43-figure2.webp)

*Рисунок английского исходника, PDF p.43, #256.*

<!-- Source EN PDF p.43, block 257 -->

④ Нажмите Save для завершения распознавания.

<!-- Source EN PDF p.43, block 258 -->

(4) Нажмите Calibrate для получения начальных условий белых точек и других параметров ниже.

<!-- Source EN PDF p.44, block 259 -->

![Рисунок английского исходника, PDF p.44, #259](/docs/rockchip-isp30-color-optimization/assets/en-p44-figure1.webp)

*Рисунок английского исходника, PDF p.44, #259.*

<!-- Source EN PDF p.44, block 260 -->

![Рисунок английского исходника, PDF p.44, #260](/docs/rockchip-isp30-color-optimization/assets/en-p44-figure2.webp)

*Рисунок английского исходника, PDF p.44, #260.*

| Источник | U0 | U1 | U2 | U3 | U4 | U5 |
|---|---|---|---|---|---|---|
| A | 50 | 54 | 70 | 78 | 110 | 142 |
| CWF | 50 | 54 | 70 | 78 | 110 | 142 |
| D50 | 50 | 54 | 70 | 78 | 110 | 142 |
| D65 | 50 | 54 | 70 | 78 | 110 | 142 |
| D75 | 50 | 54 | 70 | 78 | 110 | 142 |
| HZ | 50 | 54 | 70 | 78 | 110 | 142 |
| TL84 | 50 | 54 | 70 | 78 | 110 | 142 |

| Источник | Th0 | Th1 | Th2 | Th3 | Th4 | Th5 |
|---|---|---|---|---|---|---|
| A | 0.2 | 0.2 | 0.2 | 0.76 | 1 | 4 |
| CWF | 0.2 | 0.2 | 0.2 | 0.76 | 1 | 4 |
| D50 | 0.2 | 0.2 | 0.2 | 0.76 | 1 | 4 |
| D65 | 0.2 | 0.2 | 0.2 | 0.76 | 1 | 4 |
| D75 | 0.2 | 0.2 | 0.2 | 0.76 | 1 | 4 |
| HZ | 0.2 | 0.2 | 0.2 | 0.76 | 1 | 4 |
| TL84 | 0.2 | 0.2 | 0.2 | 0.76 | 1 | 4 |

<!-- Source EN PDF p.44, block 261 -->

(5) Нажмите AWB Simulaton, импортируйте raw для A, CWF, D50, D65, D75, HZ и TL84 и проверьте точность обнаружения белых точек.

<!-- Source EN PDF p.44, block 262 -->

(6) Изменяйте окна UV или XY либо TH в YUV, повышая точность обнаружения белых точек мишени при каждом источнике.

<!-- Source EN PDF p.45, block 263 -->

(7) Нажмите Save.

<!-- Source EN PDF p.45, block 264 -->

(8) Повторяйте (5)–(7), пока обнаружение белых точек всех источников не станет приемлемым.

<!-- Source EN PDF p.45, block 265 -->

(9) Замечания:

<!-- Source EN PDF p.45, block 266 -->

① Настройте границы так, чтобы белые точки находились внутри окна, а небелые — снаружи; обычно полностью выполнить это невозможно.

<!-- Source EN PDF p.45, block 267 -->

② Диапазоны средних окон всех источников на траектории абсолютно чёрного тела должны быть непрерывными по x. Три типа линий обозначают три размера окон; в текущей версии малых окон нет.

<!-- Source EN PDF p.45, block 268 -->

Неправильный пример: диапазоны больших окон непрерывны, но между средними окнами есть разрыв, отмеченный стрелками ниже.

<!-- Source EN PDF p.45, block 269 -->

![Рисунок английского исходника, PDF p.45, #269](/docs/rockchip-isp30-color-optimization/assets/en-p45-figure1.webp)

*Рисунок английского исходника, PDF p.45, #269.*

<!-- Source EN PDF p.45, block 270 -->

Правильный пример:

<!-- Source EN PDF p.45, block 271 -->

![Рисунок английского исходника, PDF p.45, #271](/docs/rockchip-isp30-color-optimization/assets/en-p45-figure2.webp)

*Рисунок английского исходника, PDF p.45, #271.*

<!-- Source EN PDF p.45, block 272 -->

③ Для источников A и hz диапазон по y в XY можно сузить; для d50 и d65 диапазон по y в XY можно расширить.

<!-- Source EN PDF p.45, block 273 -->

④ Средние и большие окна источников с близкой цветовой температурой должны быть непрерывны по y: CWF и TL84.

<!-- Source EN PDF p.45, block 274 -->

⑤ Диапазоны всех источников в UV не должны иметь разрывов.

<!-- Source EN PDF p.45, block 275 -->

⑥ Границы разных источников могут пересекаться, но не одновременно в XY и UV.

<!-- Source EN PDF p.45, block 276 -->

⑦ Разделяйте пространство UV с учётом XY, чтобы исключить небелые точки.

<!-- Source EN PDF p.45, block 277 -->

Если обведённое седьмое поле при D75 попадает в диапазон hz, оно распознаётся как белая точка.

<!-- Source EN PDF p.46, block 278 -->

![Рисунок английского исходника, PDF p.46, #278](/docs/rockchip-isp30-color-optimization/assets/en-p46-figure1.webp)

*Рисунок английского исходника, PDF p.46, #278.*

<!-- Source EN PDF p.46, block 279 -->

После повторной настройки седьмое поле B при D75 не принадлежит одному источнику в XY и UV и поэтому не распознаётся как белая точка.

<!-- Source EN PDF p.46, block 280 -->

![Рисунок английского исходника, PDF p.46, #280](/docs/rockchip-isp30-color-optimization/assets/en-p46-figure2.webp)

*Рисунок английского исходника, PDF p.46, #280.*

<!-- Source EN PDF p.46, block 281 -->

⑧ Если небелая точка попадает в диапазоны белых точек XY и UV, её можно исключить уменьшением TH в YUV или добавлением диапазона небелых точек.

<!-- Source EN PDF p.46, block 282 -->

⑨ Если белая точка попадает в диапазоны XY и UV, но не признаётся белой, она может быть исключена из-за выхода за диапазон яркости, попадания в диапазон небелых точек либо из-за значения меньше TH, не позволяющего войти в диапазон белых точек YUV.

<!-- Source EN PDF p.46, block 283 -->

#### 2.3.5 Проверка параметров калибровки AWB

<!-- Source EN PDF p.46, block 284 -->

Последовательно импортируйте калибровочные изображения и выполняйте обнаружение белых точек. В первую очередь обеспечьте низкую долю пропусков, затем соответственно уменьшайте ложные определения.

<!-- Source EN PDF p.46, block 285 -->

Итоговые условия белых точек:

<!-- Source EN PDF p.47, block 286 -->

![Рисунок английского исходника, PDF p.47, #286](/docs/rockchip-isp30-color-optimization/assets/en-p47-figure1.webp)

*Рисунок английского исходника, PDF p.47, #286.*

<!-- Source EN PDF p.47, block 287 -->

Результаты проверки белых точек:

<!-- Source EN PDF p.47, block 288 -->

Источник A

<!-- Source EN PDF p.47, block 289 -->

![Рисунок английского исходника, PDF p.47, #289](/docs/rockchip-isp30-color-optimization/assets/en-p47-figure2.webp)

*Рисунок английского исходника, PDF p.47, #289.*

<!-- Source EN PDF p.47, block 290 -->

CWF:

<!-- Source EN PDF p.48, block 291 -->

![Рисунок английского исходника, PDF p.48, #291](/docs/rockchip-isp30-color-optimization/assets/en-p48-figure1.webp)

*Рисунок английского исходника, PDF p.48, #291.*

<!-- Source EN PDF p.48, block 292 -->

D50

<!-- Source EN PDF p.48, block 293 -->

![Рисунок английского исходника, PDF p.48, #293](/docs/rockchip-isp30-color-optimization/assets/en-p48-figure2.webp)

*Рисунок английского исходника, PDF p.48, #293.*

<!-- Source EN PDF p.48, block 294 -->

D65

<!-- Source EN PDF p.49, block 295 -->

![Рисунок английского исходника, PDF p.49, #295](/docs/rockchip-isp30-color-optimization/assets/en-p49-figure1.webp)

*Рисунок английского исходника, PDF p.49, #295.*

<!-- Source EN PDF p.49, block 296 -->

D75

<!-- Source EN PDF p.49, block 297 -->

![Рисунок английского исходника, PDF p.49, #297](/docs/rockchip-isp30-color-optimization/assets/en-p49-figure2.webp)

*Рисунок английского исходника, PDF p.49, #297.*

<!-- Source EN PDF p.49, block 298 -->

HZ

<!-- Source EN PDF p.50, block 299 -->

![Рисунок английского исходника, PDF p.50, #299](/docs/rockchip-isp30-color-optimization/assets/en-p50-figure1.webp)

*Рисунок английского исходника, PDF p.50, #299.*

<!-- Source EN PDF p.50, block 300 -->

TL84

<!-- Source EN PDF p.50, block 301 -->

![Рисунок английского исходника, PDF p.50, #301](/docs/rockchip-isp30-color-optimization/assets/en-p50-figure2.webp)

*Рисунок английского исходника, PDF p.50, #301.*

<!-- Source EN PDF p.50, block 302 -->

### 2.4 Диагностика распространённых проблем

<!-- Source EN PDF p.50, block 303 -->

Для устранения аномалий баланса белого обычно требуется получить журналы и raw, проанализировать причину и изменить условия белых точек либо параметры стратегии.

<!-- Source EN PDF p.50, block 304 -->

##### 2.4.0.1 Получение и анализ журналов

<!-- Source EN PDF p.50, block 305 -->

Для отладочного журнала AWB используется команда export persist_camera_engine_log=0x2ff4.

<!-- Source EN PDF p.51, block 306 -->

###### 2.4.0.1.1 Интерпретация A (заголовок оригинала)

<!-- Source EN PDF p.51, block 307 -->

##### 2.4.0.2 Интерпретация журнала AWB (на примере вывода последовательного порта или adb)

<!-- Source EN PDF p.51, block 308 -->

###### 2.4.0.2.1 (1) Журнал управления и режима

<!-- Source EN PDF p.51, block 309 -->

![Рисунок английского исходника, PDF p.51, #309](/docs/rockchip-isp30-color-optimization/assets/en-p51-figure1.webp)

*Рисунок английского исходника, PDF p.51, #309.*

Расшифровка читаемого текста; обрезанные исходником части не восстанавливаются:

```text
[AWB]:XCAM INFO (1782) rk_aiq_awb_algo_v201.cpp:1979: AwbInitV201: (enter)
[AWB]:XCAM INFO (1782) rk_aiq_awb_algo_v201.cpp:2040: AwbInitV201: (exit)
[AWB]:XCAM INFO (1782) rk_aiq_awb_algo_v201.cpp:2070: AwbPrepareV201: (enter)
[AWB]:XCAM INFO (1782) rk_aiq_awb_algo_v201.cpp:2148: hdr_working_mode(0), remosaic_cfg.enable (0)
[AWB]:XCAM INFO (1782) rk_aiq_awb_algo_v201.cpp:2149: AwbPrepareV201: (exit)
[AWB]:XCAM INFO (1782) rk_aiq_awb_itf.cpp:102: ---------------------------------------------frame_id (-1)---------------------------------------------
[AWB]:XCAM DEBUG rk_aiq_awb_algo_v201.cpp:2469: AwbReconfigV201: byPass: 0  mode( 0-manual 1-auto):1
[AWB]:XCAM INFO (1782) rk_aiq_awb_itf.cpp:250: processing awb_gain_algo (1.905082,1.000000,1.000000,1.978512)
[AWB]:XCAM INFO (1782) rk_aiq_awb_itf.cpp:102: ---------------------------------------------frame_id (0)---------------------------------------------
```

<!-- Source EN PDF p.51, block 310 -->

hdr_working_mode, равный 0, означает обычный режим; иначе используется HDR.

<!-- Source EN PDF p.51, block 311 -->

byPass, равный 0, означает включённую коррекцию баланса белого; 1 означает отключённую.

<!-- Source EN PDF p.51, block 312 -->

mode, равный 0, означает ручной баланс белого; 1 означает автоматический.

<!-- Source EN PDF p.51, block 313 -->

frame_id — идентификатор кадра.

<!-- Source EN PDF p.51, block 314 -->

processing awb_gain_algo — итоговый wbgain на выходе модуля.

<!-- Source EN PDF p.51, block 315 -->

###### 2.4.0.2.2 (2) Уровень журнала AWB export persist_camera_engine_log=0x2ff2 для общей диагностики

<!-- Source EN PDF p.51, block 317 -->

![Рисунок английского исходника, PDF p.51, #317](/docs/rockchip-isp30-color-optimization/assets/en-p51-figure2.webp)

*Рисунок английского исходника, PDF p.51, #317.*

Расшифровка читаемого текста; обрезанные исходником части не восстанавливаются:

```text
2: ---------------------------------------------frame_id (1)---------------------------------------------
68: ***1th calculate wbgain***
52: AwbGainClip, Input CCT : 5800.018555, CRI : -0.124677
09: AwbGainClip, Output CCT : 5800.018555, CRI : -0.124677
09: AwbGainAdjust2, Input CCT : 5800.018555, CRI : -0.124677
50: AwbGainAdjust2, Output CCT : 5800.018066, CRI : -0.124677
3:
7: wbgain_s5(after damping)(rggb):(2.146030,1.000000,1.000000,2.072558), awbConverged(0) ,LVValue(6054), WPType(3),df(0.75), frameChoose(0)
0: WPNo(normal,big):(203,208),valid wp number in standard light(187), valid wp number in extra light(0),
2: select white point range type (0-normal xy range,1-big xy range, 3-extra light) : 0, runInterval(0),tolerance(0.000000)
41:
0: processing awb_gain_algo (2.146030,1.000000,1.000000,2.072558)
```

<!-- Source EN PDF p.51, block 318 -->

Input и output AwbGainClip — CCT и CRI соответственно до и после ограничения диапазона wbgain.

<!-- Source EN PDF p.51, block 319 -->

Input и output AwbGainAdjust2 — CCT и CRI соответственно до и после коррекции оттенка.

<!-- Source EN PDF p.51, block 320 -->

wbgain_s5 равен сглаженному wbgain и обычно равен processing awb_gain_algo; awbConverged 0 и 1 означают соответственно отсутствие и достижение сходимости AWB.

<!-- Source EN PDF p.51, block 321 -->

LVValue — освещённость сцены.

<!-- Source EN PDF p.51, block 322 -->

WPType соответствует диапазону разбиения стратегии.

<!-- Source EN PDF p.51, block 323 -->

df — текущий коэффициент сглаживания wbGainDampFactor.

<!-- Source EN PDF p.51, block 324 -->

frameChoose 0, 1 и 2 означают использование короткого, среднего и длинного кадров соответственно как входа аппаратной статистики AWB.

<!-- Source EN PDF p.51, block 325 -->

WPNo — число белых точек среднего и большого окон.

<!-- Source EN PDF p.51, block 326 -->

VAILD WP Number in Standard Light — число действительных белых точек всех источников.

<!-- Source EN PDF p.51, block 327 -->

Select White Point Range Type 0 и 1 означают статистику белых точек соответственно среднего и большого окон.

<!-- Source EN PDF p.51, block 328 -->

runInterval — интервал выполнения в кадрах.

<!-- Source EN PDF p.51, block 329 -->

Если изменение wbgain меньше tolerance, wbgain не обновляется.

<!-- Source EN PDF p.52, block 330 -->

###### 2.4.0.2.3 (3) Уровень журнала AWB export persist_camera_engine_log=0x2ff3 для диагностики условий белых точек и стратегии

<!-- Source EN PDF p.52, block 332 -->

![Рисунок английского исходника, PDF p.52, #332](/docs/rockchip-isp30-color-optimization/assets/en-p52-figure1.webp)

*Рисунок английского исходника, PDF p.52, #332.*

Расшифровка читаемого текста; обрезанные исходником части не восстанавливаются:

```text
tf.cpp:102: ---------------------------------------------frame_id (91)---------------------------------------------
om1.cpp:868: ***91th calculate wbgain***
om2.cpp:352: AwbGainClip, Input CCT : 6534.665527, CRI : -0.122040
p:389: AwbGainClip wb gain clip, because current cri(-0.122040)< upper bound cri(-0.120000)
p:407: AwbGainClip, wbgain_s3 (rggb) (2.319863,1.000000,1.000000,1.746177)
om2.cpp:409: AwbGainClip, Output CCT : 6534.665527, CRI : -0.120000
om2.cpp:609: AwbGainAdjust2, Input CCT : 6534.665527, CRI : -0.120000
p:649: AwbGainAdjust2, wbgain_s4(2.319863,1.000000,1.000000,1.746177)
om2.cpp:650: AwbGainAdjust2, Output CCT : 6534.664551, CRI : -0.120000
p:847: Global CCT:6524.882812,CCRI:-0.119850,valid:1
p:860: ill:D65 prob: 0.923094, CCT:6514.593750, CCRI:-0.121243, valid:1
p:860: ill:D75 prob: 0.076906, CCT:6775.584961, CCRI:-0.131615, valid:1
p:860: ill:A prob: 0.000000, CCT:0.000000, CCRI:0.000000, valid:0
p:860: ill:CWF prob: 0.000000, CCT:4577.164551, CCRI:-0.118429, valid:1
201.cpp:43:
201.cpp:47: wbgain_s5(after damping)(rggb):(2.317371,1.000000,1.000000,1.750428), awbConverged(1) ,LVValue(1498), WPType(3),df(0.90), frameChoose(0)
201.cpp:50: WPNo(normal,big):(12374,12429),valid wp number in standard light(12282), valid wp number in extra light(0),
201.cpp:52: select white point range type (0-normal xy range,1-big xy range, 3-extra light) : 0, runInterval(0),tolerance(0.000000)
p:63: temporalDefaultGain for wbGainType3 (rggb):(1.327034,1.000000,1.000000,3.314321), weight (0.000000)
p:65: wbGainType1 (rggb):(0.000000,0.000000,0.000000,0.000000)
p:67: wbGainType3(rggb):(2.321654,1.000000,1.000000,1.747155)
p:70: wbgain_s1 (mix wbGainType1 and wbGainType3 ) :(2.321654,1.000000,1.000000,1.747155) is updated (1), weight of wbGainType3
p:108: A:
p:112:      stategy_result.gain (rggb):(0.000000,0.000000,0.000000,0.000000)
p:114:      prob_total(0.000000),prob_dis(0.056154),prob_LV(0.142857),prob_WPNO(0.000000)
p:116:      spatial gain(rggb):(1.883842,1.000000,1.000000,2.821964),statistics gain weigth(1.000000)
p:132:      type0: gain (rg,bg):(0.000000,0.000000) WPNo(0)
p:132:      type1: gain (rg,bg):(0.000000,0.000000) WPNo(0)
p:108: CWF:
p:112:      stategy_result.gain (rggb):(1.846224,1.000000,1.000000,2.610467)
p:114:      prob_total(0.000000),prob_dis(0.148655),prob_LV(0.142857),prob_WPNO(0.000000)
p:116:      spatial gain(rggb):(1.883842,1.000000,1.000000,2.821964),statistics gain weigth(1.000000)
p:132:      type0: gain (rg,bg):(1.846224,2.610467) WPNo(18)
p:132:      type1: gain (rg,bg):(1.860870,2.614064) WPNo(20)
p:108: D50:
p:112:      stategy_result.gain (rggb):(2.087728,1.000000,1.000000,2.081820)
p:114:      prob_total(0.000000),prob_dis(0.207562),prob_LV(0.142857),prob_WPNO(0.000000)
p:116:      spatial gain(rggb):(1.883842,1.000000,1.000000,2.821964),statistics gain weigth(1.000000)
p:132:      type0: gain (rg,bg):(2.087728,2.081820) WPNo(74)
p:132:      type1: gain (rg,bg):(2.092266,2.077117) WPNo(78)
p:108: D65:
p:112:      stategy_result.gain (rggb):(2.316112,1.000000,1.000000,1.755642)
p:114:      prob_total(0.923094),prob_dis(0.216764),prob_LV(0.142857),prob_WPNO(0.923058)
p:116:      spatial gain(rggb):(1.883842,1.000000,1.000000,2.821964),statistics gain weigth(1.000000)
p:132:      type0: gain (rg,bg):(2.316112,1.755642) WPNo(11337)
p:132:      type1: gain (rg,bg):(2.316112,1.755642) WPNo(11337)
p:108: D75:
p:112:      stategy_result.gain (rggb):(2.388181,1.000000,1.000000,1.645277)
p:114:      prob_total(0.076906),prob_dis(0.216654),prob_LV(0.142857),prob_WPNO(0.076942)
p:116:      spatial gain(rggb):(1.883842,1.000000,1.000000,2.821964),statistics gain weigth(1.000000)
p:132:      type0: gain (rg,bg):(2.388181,1.645277) WPNo(945)
p:132:      type1: gain (rg,bg):(2.389237,1.646780) WPNo(994)
p:108: Hz:
```

<!-- Source EN PDF p.52, block 333 -->

Этапы обработки от stat type0: gain до итогового processing awb_gain_algo:

<!-- Source EN PDF p.52, block 334 -->

type0: gain ==> stategy_result.gain ==> wbGainType1+wbGainType3 ==> wbgain_s1 ==> wbgain_s3 (после AwbGainClip) ==> wbgain_s4 (AwbGainAdjust, после коррекции оттенка) ==> wbgain_s5 (damp, после сглаживания) ==> processing awb_gain_algo

<!-- Source EN PDF p.52, block 335 -->

①

<!-- Source EN PDF p.52, block 336 -->

![Рисунок английского исходника, PDF p.52, #336](/docs/rockchip-isp30-color-optimization/assets/en-p52-figure2.webp)

*Рисунок английского исходника, PDF p.52, #336.*

Расшифровка читаемого текста; обрезанные исходником части не восстанавливаются:

```text
: Global
: CCT:4342.158203,CCRI:0.072367

: ill:A prob: 0.372926
: CCT:3058.074463,CCRI:0.034103

: ill:D50 prob: 0.369272
: CCT:5710.621582,CCRI:0.096392

: ill:TL84 prob: 0.233994
: CCT:4246.391602,CCRI:0.107421

: ill:CWF prob: 0.014538
: CCT:4403.761719,CCRI:-0.060823
```

<!-- Source EN PDF p.52, block 337 -->

Эта вспомогательная информация характеризует цветовую температуру сцены. Global — общая цветовая температура; ill перечисляет вероятности и цветовые температуры первых источников, участвующих в вычислении WBGain.

<!-- Source EN PDF p.52, block 338 -->

② temporalDefaultGain for wbGainType3 и weight — соответственно temporalDefaultGain в wbGainType3 и его вес.

<!-- Source EN PDF p.52, block 339 -->

③ wbGainTepType1 — WBGain, вычисленный WpType1.

<!-- Source EN PDF p.53, block 340 -->

④ wbGainType3 — WBGain, вычисленный WpType3; wbWeightType3 — его вес. Вес WpType1 равен 1-wbWeightType3.

<!-- Source EN PDF p.53, block 341 -->

⑤ wbgain_s1 — результат взвешивания wbGainTepType1 и wbGainType3; weight — вес wbGainType3.

<!-- Source EN PDF p.53, block 342 -->

⑥ stategy_result.gain — WBGain каждого источника.

<!-- Source EN PDF p.53, block 343 -->

⑦ prob_total (0.372926), prob_dis (0.151197), prob_LV (0.142857) и prob_WPNO (0.383987) обозначают соответственно общую вероятность, вероятность по расстоянию, яркости и числу белых точек каждого источника.

<!-- Source EN PDF p.53, block 344 -->

⑧ spatial gain (rggb) :(1.745900, 1.000000, 1.000000, 1.824126) и statistics gain weigth (1.000000) обозначают соответственно dayGain (WBGain стратегии) каждого источника и вероятность использования WBGain статистических белых точек. Вероятность WBGain стратегии равна 1 - statistics gain weigth.

<!-- Source EN PDF p.53, block 345 -->

⑨ type0: gain (rg,bg):(1.287584,2.843158) WPNo(7707) — усиление баланса белого и число белых точек среднего окна.

<!-- Source EN PDF p.53, block 346 -->

⑩ type1: gain (rg,bg):(1.291619,2.862351) WPNo(8557) — усиление баланса белого и число белых точек большого окна.

<!-- Source EN PDF p.53, block 347 -->

#### 2.4.1 Диагностика по журналу

<!-- Source EN PDF p.53, block 348 -->

① Если WPNo мало, хотя в сцене есть белые точки, следует перенастроить условия их обнаружения.

<!-- Source EN PDF p.53, block 349 -->

② Проверьте, равен ли statistics gain weigth каждого источника 1 и влияет ли усиление стратегии.

<!-- Source EN PDF p.53, block 350 -->

③ Проверьте, равен ли вес wbWeightType3 1:

<!-- Source EN PDF p.53, block 351 -->

Если белых точек действительно мало, но wbGainType3 лучше соответствует реальной цветовой температуре, измените WP_THL и WP_THH, отнеся текущую сцену к WpType3.

<!-- Source EN PDF p.53, block 352 -->

В остальных случаях выполняйте настройку согласно первым двум пунктам.

<!-- Source EN PDF p.53, block 353 -->

#### 2.4.2 Захват RAW и моделирование

<!-- Source EN PDF p.53, block 354 -->

Если требуется перенастроить условия белых точек либо журнал не выявляет проблему, захватите raw для моделирования обнаружения и изучения статистики белых точек каждого источника.

<!-- Source EN PDF p.53, block 355 -->

##### 2.4.2.1 (1) Пример 1

<!-- Source EN PDF p.53, block 356 -->

Справа показана проблемная сцена, слева — результат перенастройки условий белых точек по захваченному изображению.

<!-- Source EN PDF p.54, block 357 -->

![Рисунок английского исходника, PDF p.54, #357](/docs/rockchip-isp30-color-optimization/assets/en-p54-figure1.webp)

*Рисунок английского исходника, PDF p.54, #357.*

<!-- Source EN PDF p.54, block 358 -->

Порядок действий:

<!-- Source EN PDF p.54, block 359 -->

① Захватите изображение 1.

<!-- Source EN PDF p.54, block 360 -->

② Откройте RKISPCalibrationTool и импортируйте json.

<!-- Source EN PDF p.54, block 361 -->

③ Чтобы видеть распределение белых и небелых полей мишени при стандартных источниках, снова импортируйте все калибровочные изображения через Load Raw Files и нажмите FindChart для распознавания. Не нажимайте Calibrate. Нажмите Draw WPC From IQ Param для загрузки условий белых точек и отображения распределения полей.

<!-- Source EN PDF p.54, block 362 -->

![Рисунок английского исходника, PDF p.54, #362](/docs/rockchip-isp30-color-optimization/assets/en-p54-figure2.webp)

*Рисунок английского исходника, PDF p.54, #362.*

<!-- Source EN PDF p.54, block 363 -->

④ В AWB Simulation нажмите Load Image и импортируйте raw-изображение 1. Изображение и результат обнаружения белых точек обновятся одновременно, как показано ниже.

<!-- Source EN PDF p.55, block 364 -->

![Рисунок английского исходника, PDF p.55, #364](/docs/rockchip-isp30-color-optimization/assets/en-p55-figure1.webp)

*Рисунок английского исходника, PDF p.55, #364.*

<!-- Source EN PDF p.55, block 365 -->

Обнаруженных белых точек очень мало, а изображение действительно тёмное. Подобные серые области, обведённые ниже, должны определяться как белые точки.

<!-- Source EN PDF p.55, block 366 -->

![Рисунок английского исходника, PDF p.55, #366](/docs/rockchip-isp30-color-optimization/assets/en-p55-figure2.webp)

*Рисунок английского исходника, PDF p.55, #366.*

<!-- Source EN PDF p.55, block 367 -->

⑤ Щёлкните серую область изображения.

<!-- Source EN PDF p.55, block 368 -->

Проверьте попадание отображённой точки в диапазоны белых точек XY и UV. Если она вне диапазонов, измените условия так, чтобы включить её.

<!-- Source EN PDF p.55, block 369 -->

AWB Simulaton также показывает R G B и Y точки. Сравните их с limitRange в JSON. При выходе за диапазон можно немного расширить limit Range. У очень тёмных и ярких точек шум либо насыщение канала отклоняет Rgain и Bgain от реальных значений, поэтому требуется компромисс при выборе диапазона.

<!-- Source EN PDF p.55, block 370 -->

Если точка находится внутри limitRange и диапазонов XY и UV, но не определяется как белая, проверьте TH в YUV. В дальнейшем AWB Simulaton также показывает th точки; используйте это значение для настройки TH в YUV.

<!-- Source EN PDF p.56, block 371 -->

⑥ После настройки нажмите Save в AWB, затем Run Simlation в AWB Simulation для повторного моделирования.

<!-- Source EN PDF p.56, block 372 -->

После изменения диапазонов XY и UV обнаружение белых точек имеет вид ниже; аномалия баланса белого в примере устранена.

<!-- Source EN PDF p.56, block 373 -->

![Рисунок английского исходника, PDF p.56, #373](/docs/rockchip-isp30-color-optimization/assets/en-p56-figure1.webp)

*Рисунок английского исходника, PDF p.56, #373.*

<!-- Source EN PDF p.56, block 374 -->

##### 2.4.2.2 (2) Пример 2 (обновлённый интерфейс моделирования)

<!-- Source EN PDF p.56, block 375 -->

###### 2.4.2.2.1 a. Получение RAW онлайн (пока не поддерживается)

<!-- Source EN PDF p.56, block 376 -->

После соединения инструмента с платой кнопка Get online Image получает изображение онлайн и автоматически обновляет результаты моделирования, упрощая отладку относительно примера 1. Остальные шаги приведены в пунктах ④⑤⑥ примера 1.

<!-- Source EN PDF p.57, block 377 -->

![Рисунок английского исходника, PDF p.57, #377](/docs/rockchip-isp30-color-optimization/assets/en-p57-figure1.webp)

*Рисунок английского исходника, PDF p.57, #377.*

<!-- Source EN PDF p.57, block 378 -->

Примечание: полученное изображение сохраняется в корневом каталоге инструмента с расширением .dat2, например awbinput_rgb_w2880_h1616_ds1_fr1453492.dat2. Load Image этого интерфейса также поддерживает данный формат.

<!-- Source EN PDF p.57, block 379 -->

###### 2.4.2.2.2 b. Просмотр белых точек среднего и большого окон и точек дополнительных и исключающих окон

<!-- Source EN PDF p.57, block 381 -->

Соответствующие кнопки показывают белые точки среднего и большого окон и точки дополнительных и исключающих окон. В оригинале здесь оставлена неотрисованная ссылка: ! [image-20230201154517001] (Rockchip_color_optimization_guide_isp2x_pngimage-20230201154517001.png).

<!-- Source EN PDF p.57, block 382 -->

###### 2.4.2.2.3 c. Вычисление общего WBGAIN

<!-- Source EN PDF p.57, block 383 -->

Неотрисованная ссылка на изображение в оригинале: ! [image-20230201155238824] (Rockchip_color_optimization_guide_isp2x_pngimage-20230201155238824.png).

<!-- Source EN PDF p.57, block 384 -->

Итоговый WBGAIN вычисляется взвешиванием белых точек каждого источника. Это отличается от реального алгоритма, содержащего дополнительные стратегии. В рисунке, на который ссылается оригинал, среднее окно содержит 38125 точек с wbgain (1.549, 1.665), большое — 38742 точки с wbgain (1.548, 1.666).

<!-- Source EN PDF p.57, block 385 -->

Красную область можно редактировать, изменяя вес. При изменении WP Number автоматически обновляются prob справа и соответствующие данные строки Statistics.

<!-- Source EN PDF p.57, block 386 -->

###### 2.4.2.2.4 d. Офлайн-моделирование BLC-LSC-WB-CCM-GAMMA

<!-- Source EN PDF p.57, block 387 -->

Функция позволяет просматривать влияние разных WBgain для отладки AWB, влияние LSC разных источников для отладки LSC, а также проверять аномалии RAW и выполнять подобные проверки.

<!-- Source EN PDF p.58, block 388 -->

![Рисунок английского исходника, PDF p.58, #388](/docs/rockchip-isp30-color-optimization/assets/en-p58-figure1.webp)

*Рисунок английского исходника, PDF p.58, #388.*

<!-- Source EN PDF p.58, block 389 -->

Нажмите Run Simulator2 для получения результата blc-lsc-wb-ccm-gamma. Применяемые данные BLC, LSC, CCM и Gamma берутся из JSON и выводятся в окне журнала калибровки.

<!-- Source EN PDF p.59, block 390 -->

![Рисунок английского исходника, PDF p.59, #390](/docs/rockchip-isp30-color-optimization/assets/en-p59-figure1.webp)

*Рисунок английского исходника, PDF p.59, #390.*

Расшифровка читаемого текста; обрезанные исходником части не восстанавливаются:

```text
Width: 2560
Height: 1440
Bits: 10 bit
Bayer: BGGR
->Info: Load JsonIQ normal: day
->INFO: load
sc4336_OT01_40IRC_F16.json
successfully.
->INFO(AWB): init uv/xy wpc ok.
->INFO(AWB): use D65 CCM parameter.
->INFO(AWB): ccmMatrix:1.3683,-0.3732
,0.0049
->INFO(LSC): Raw Image loaded
successfully.
->Info: Load JsonIQ normal: day
->INFO: load
sc4336_OT01_40IRC_F16.json
successfully.
->INFO(AWB): init uv/xy wpc ok.
->INFO(AWB): use TL84 CCM parameter.
->INFO(AWB): ccmMatrix:1.2447,-0.2877
,0.0429
->INFO(AWB): Raw Image loaded
successfully.
->INFO(AWB): Load
rkisp_sc4336_D75_2560_1440_10bpp_1.80x
_0.0400s_normal_normL_single_104803899
.raw successfully
->INFO(AWB): BlcValue(12bit)= 254 ,254
,254 ,254
->INFO(AWB): D75 use D50 LSC
parameter.
->INFO(AWB): R:2246 ,1970 ,1760 ,1607
->INFO(AWB): Gr:2211 ,1901 ,1702 ,1578
->INFO(AWB): Gb:2264 ,1942 ,1757 ,1626
->INFO(AWB): B:2197 ,1979 ,1747 ,1625
->INFO(AWB): D75 use A CCM parameter.
->INFO(AWB): ccmMatrix:1.2380,-0.7220
,0.4840
```

<!-- Source EN PDF p.59, block 391 -->

Применяемый wbgain берётся из среднего окна. Его можно отредактировать непосредственно, затем нажать Run Simulator2 для обновления моделирования.

<!-- Source EN PDF p.59, block 392 -->

##### 2.4.2.3 (3) Пример 3 (настройка YUV TH)

<!-- Source EN PDF p.59, block 393 -->

Для проверки, вызван ли пропуск белых точек неверной настройкой yuv th, выполните следующие действия:

<!-- Source EN PDF p.59, block 394 -->

a. Определите текущий источник по диапазонам XY и UV, в которые попадает точка.

<!-- Source EN PDF p.59, block 395 -->

b. В AWB Simulator проверьте, превышает ли distance соответствующей строки источника TH. Если да:

<!-- Source EN PDF p.60, block 396 -->

Определите столбцы строки источника, соответствующие U условия YUV, и увеличьте их th.

<!-- Source EN PDF p.60, block 397 -->

Конкретные действия:

<!-- Source EN PDF p.60, block 398 -->

На рисунке ниже поле 22 мишени не полностью распознано как белое. Причина — distance > th (0.3125>0.1875) для источника D65.

<!-- Source EN PDF p.60, block 399 -->

![Рисунок английского исходника, PDF p.60, #399](/docs/rockchip-isp30-color-optimization/assets/en-p60-figure1.webp)

*Рисунок английского исходника, PDF p.60, #399.*

<!-- Source EN PDF p.60, block 400 -->

Для D65 точка отображается в u 60 между u1(54) и u2(70). Поэтому настройте соответствующие пороги th1 и th2, как показано ниже, и определяйте направление изменения по результатам обнаружения белых точек.

<!-- Source EN PDF p.60, block 401 -->

![Рисунок английского исходника, PDF p.60, #401](/docs/rockchip-isp30-color-optimization/assets/en-p60-figure2.webp)

*Рисунок английского исходника, PDF p.60, #401.*

<!-- Source EN PDF p.60, block 402 -->

Примечание:

<!-- Source EN PDF p.60, block 403 -->

Исключение небелых точек посредством yuv th выполняется аналогично, но порог уменьшается; при этом нельзя нарушать обнаружение белых точек.

<!-- Source EN PDF p.60, block 404 -->

#### 2.4.3 Примеры особых проблем

<!-- Source EN PDF p.60, block 405 -->

(1) В приложении сетевой камеры выбран режим естественного освещения, из-за чего автоматический баланс белого не включён.

<!-- Source EN PDF p.60, block 406 -->

По журналу текущее значение mode=1; оригинал называет его ручным режимом.

<!-- Source EN PDF p.60, block 407 -->

![Рисунок английского исходника, PDF p.60, #407](/docs/rockchip-isp30-color-optimization/assets/en-p60-figure3.webp)

*Рисунок английского исходника, PDF p.60, #407.*

Расшифровка читаемого текста; обрезанные исходником части не восстанавливаются:

```text
[09:51:39.57935][AWB]:XCAM DEBUG rk_aiq_awb_algo_v200.cpp:2795: AwbReConfigV200: byPass: 0  mode:1
```

<!-- Source EN PDF p.60, block 408 -->

Изменение режима баланса белого устранило проблему.

<!-- Source EN PDF p.61, block 409 -->

(2) При калибровке белые точки источников HZ и A распределялись несосредоточенно.

<!-- Source EN PDF p.61, block 410 -->

![Рисунок английского исходника, PDF p.61, #410](/docs/rockchip-isp30-color-optimization/assets/en-p61-figure1.webp)

*Рисунок английского исходника, PDF p.61, #410.*

<!-- Source EN PDF p.61, block 411 -->

Фактический результат ниже показывает неверный баланс белого.

<!-- Source EN PDF p.61, block 412 -->

![Рисунок английского исходника, PDF p.61, #412](/docs/rockchip-isp30-color-optimization/assets/en-p61-figure2.webp)

*Рисунок английского исходника, PDF p.61, #412.*

<!-- Source EN PDF p.61, block 413 -->

Последующая проверка выявила неподходящий ИК-фильтр, не отсекавший ближний инфракрасный диапазон. Замена фильтра устранила проблему.

<!-- Source EN PDF p.61, block 414 -->

(3) Колебания оценки источника модулем CC вызывают колебания цвета.

<!-- Source EN PDF p.61, block 415 -->

![Рисунок английского исходника, PDF p.61, #415](/docs/rockchip-isp30-color-optimization/assets/en-p61-figure3.webp)

*Рисунок английского исходника, PDF p.61, #415.*

Расшифровка читаемого текста; обрезанные исходником части не восстанавливаются:

```text
Find result - 143 hits
Line 5698: [00:02:57.712232][ACCM]:XCAM DEBUG rk_aiq_accm_algo.cpp:56: wbGain:1.262492,0.988665, estimation illuminant is D50(2)
Line 5699: [00:02:57.712232][ACCM]:XCAM DEBUG rk_aiq_accm_algo.cpp:56: wbGain:1.262492,0.988665, estimation illuminant is D50(2)
Line 5809: [00:02:57.811349][ACCM]:XCAM DEBUG rk_aiq_accm_algo.cpp:56: wbGain:1.262492,0.988665, estimation illuminant is D50(2)
Line 5810: [00:02:57.811349][ACCM]:XCAM DEBUG rk_aiq_accm_algo.cpp:56: wbGain:1.262492,0.988665, estimation illuminant is D50(2)
Line 5920: [00:02:58.561261][ACCM]:XCAM DEBUG rk_aiq_accm_algo.cpp:56: wbGain:1.267507,0.983502, estimation illuminant is D50(2)
Line 5921: [00:02:58.561261][ACCM]:XCAM DEBUG rk_aiq_accm_algo.cpp:56: wbGain:1.267507,0.983502, estimation illuminant is D50(2)
Line 6031: [00:02:58.155059][ACCM]:XCAM DEBUG rk_aiq_accm_algo.cpp:56: wbGain:1.267507,0.983502, estimation illuminant is D50(2)
Line 6032: [00:02:58.155059][ACCM]:XCAM DEBUG rk_aiq_accm_algo.cpp:56: wbGain:1.267507,0.983502, estimation illuminant is D50(2)
Line 6142: [00:02:58.366345][ACCM]:XCAM DEBUG rk_aiq_accm_algo.cpp:56: wbGain:1.271833,0.979029, estimation illuminant is D50(2)
Line 6143: [00:02:58.366345][ACCM]:XCAM DEBUG rk_aiq_accm_algo.cpp:56: wbGain:1.271833,0.979029, estimation illuminant is D50(2)
Line 6253: [00:02:58.465620][ACCM]:XCAM DEBUG rk_aiq_accm_algo.cpp:56: wbGain:1.271833,0.979029, estimation illuminant is D50(2)
Line 6254: [00:02:58.465620][ACCM]:XCAM DEBUG rk_aiq_accm_algo.cpp:56: wbGain:1.271833,0.979029, estimation illuminant is D50(2)
Line 6364: [00:02:58.577856][ACCM]:XCAM DEBUG rk_aiq_accm_algo.cpp:56: wbGain:1.271833,0.979029, estimation illuminant is D50(2)
Line 6365: [00:02:58.577856][ACCM]:XCAM DEBUG rk_aiq_accm_algo.cpp:56: wbGain:1.271833,0.979029, estimation illuminant is D50(2)
Line 6475: [00:02:58.776105][ACCM]:XCAM DEBUG rk_aiq_accm_algo.cpp:56: wbGain:1.275650,0.975244, estimation illuminant is D65(3)
Line 6476: [00:02:58.776105][ACCM]:XCAM DEBUG rk_aiq_accm_algo.cpp:56: wbGain:1.275650,0.975244, estimation illuminant is D65(3)
Line 6586: [00:02:58.987769][ACCM]:XCAM DEBUG rk_aiq_accm_algo.cpp:56: wbGain:1.279142,0.971930, estimation illuminant is D65(3)
Line 6587: [00:02:58.987769][ACCM]:XCAM DEBUG rk_aiq_accm_algo.cpp:56: wbGain:1.279142,0.971930, estimation illuminant is D65(3)
Line 6697: [00:02:59.85831][ACCM]:XCAM DEBUG rk_aiq_accm_algo.cpp:56: wbGain:1.279142,0.971930, estimation illuminant is D65(3)
Line 6698: [00:02:59.85831][ACCM]:XCAM DEBUG rk_aiq_accm_algo.cpp:56: wbGain:1.279142,0.971930, estimation illuminant is D65(3)
Line 6808: [00:02:59.296966][ACCM]:XCAM DEBUG rk_aiq_accm_algo.cpp:56: wbGain:1.282218,0.968997, estimation illuminant is D65(3)
Line 6809: [00:02:59.296966][ACCM]:XCAM DEBUG rk_aiq_accm_algo.cpp:56: wbGain:1.282218,0.968997, estimation illuminant is D65(3)
Line 6919: [00:02:59.409406][ACCM]:XCAM DEBUG rk_aiq_accm_algo.cpp:56: wbGain:1.282218,0.968997, estimation illuminant is D65(3)
Line 6920: [00:02:59.409406][ACCM]:XCAM DEBUG rk_aiq_accm_algo.cpp:56: wbGain:1.282218,0.968997, estimation illuminant is D65(3)
Line 7030: [00:02:59.522048][ACCM]:XCAM DEBUG rk_aiq_accm_algo.cpp:56: wbGain:1.282218,0.968997, estimation illuminant is D65(3)
Line 7031: [00:02:59.522048][ACCM]:XCAM DEBUG rk_aiq_accm_algo.cpp:56: wbGain:1.282218,0.968997, estimation illuminant is D65(3)
Line 7141: [00:02:59.719781][ACCM]:XCAM DEBUG rk_aiq_accm_algo.cpp:56: wbGain:1.285019,0.966382, estimation illuminant is D65(3)
Line 7142: [00:02:59.719781][ACCM]:XCAM DEBUG rk_aiq_accm_algo.cpp:56: wbGain:1.285019,0.966382, estimation illuminant is D65(3)
Line 7252: [00:02:59.945211][ACCM]:XCAM DEBUG rk_aiq_accm_algo.cpp:56: wbGain:1.287606,0.963857, estimation illuminant is D65(3)
Line 7253: [00:02:59.945211][ACCM]:XCAM DEBUG rk_aiq_accm_algo.cpp:56: wbGain:1.287606,0.963857, estimation illuminant is D65(3)
```

<!-- Source EN PDF p.61, block 416 -->

Увеличьте value узла tolerance в JSON. Если изменение wbgain меньше этого значения, обновление не выполняется, что повышает стабильность. В примере параметр XML изменён на значение ниже.

<!-- Source EN PDF p.62, block 417 -->

```text
<tolerance index="1" type="struct" size="[1 1]">
    <LV index="1" type="double" size="[1 4]">
        [0 64 128 256.0000 ]
    </LV>
    <value index="1" type="double" size="[1 4]">
        [0.05 0.05 0.05 0.05 ]
    </value>
</tolerance>
```

<!-- Source EN PDF p.62, block 418 -->

## 3 Базовая коррекция цвета CCM

<!-- Source EN PDF p.62, block 419 -->

### 3.1 Описание функции

<!-- Source EN PDF p.62, block 420 -->

Спектральная характеристика датчика не может точно совпасть с откликом человеческого зрения. Матрица цветокоррекции CCM корректирует перекрёстное влияние и интенсивность спектрального отклика, приближая цвет захваченного изображения к человеческому восприятию.

<!-- Source EN PDF p.62, block 421 -->

Инструмент калибровки CCM поддерживает предварительную калибровку матрицы 3×3 CCM (aij) по 24-полевой мишени.

<!-- Source EN PDF p.62, block 422 -->

![Рисунок английского исходника, PDF p.62, #422](/docs/rockchip-isp30-color-optimization/assets/en-p62-figure1.webp)

*Рисунок английского исходника, PDF p.62, #422.*

```text
[R_CC, G_CC, B_CC]^T = [[a11,a12,a13],[a21,a22,a23],[a31,a32,a33]] * [R_camera,G_camera,B_camera]^T
```

<!-- Source EN PDF p.62, block 423 -->

Поддерживаются несколько CCM для разных цветовых температур. Во время работы ISP глобальная или локальная насыщенность изменяется по узлу gain параметров IQ, динамически корректируя коэффициенты CCM.

<!-- Source EN PDF p.62, block 424 -->

![Рисунок английского исходника, PDF p.62, #424](/docs/rockchip-isp30-color-optimization/assets/en-p62-figure2.webp)

*Рисунок английского исходника, PDF p.62, #424.*

```text
[R_CC,G_CC,B_CC]^T = alpha * scale * [[a11-1,a12,a13],[a21,a22-1,a23],[a31,a32,a33-1]] * [R_camera,G_camera,B_camera]^T + [R_camera,G_camera,B_camera]^T
```

<!-- Source EN PDF p.62, block 425 -->

### 3.2 Основные параметры

<!-- Source EN PDF p.62, block 426 -->

Параметры ISP находятся в узле ccm_calib файла IQ json и действуют только в автоматическом режиме.

<!-- Source EN PDF p.62, block 427 -->

#### 3.2.1 Включение и выбор режима

<!-- Source EN PDF p.62, block 428 -->

В узле control.

<!-- Source EN PDF p.63, block 429 -->

| Параметр | Описание |
|---|---|
| enable | Переключатель цветокоррекции, 0 или 1; 1 включает. |
| wbgain_tolerance | Допуск изменения усиления баланса белого для цветокоррекции. Разность статистических усилений ниже порога означает стабильность; диапазон 0.0-1, рекомендуется 0.3. |
| gain_tolerance | Допуск изменения усиления экспозиции для цветокоррекции. Разность статистических усилений ниже порога означает стабильность; диапазон 0.0-1, рекомендуется 0.5. |

<!-- Source EN PDF p.63, block 430 -->

#### 3.2.2 Коррекция яркости и насыщенности

<!-- Source EN PDF p.63, block 431 -->

В узле lumaCCM.

<!-- Source EN PDF p.63, block 432 -->

##### 3.2.2.1 Коррекция насыщенности по яркости пикселя

<!-- Source EN PDF p.63, block 433 -->

Для пикселей заданного диапазона Y можно изменять интенсивность цветокоррекции.

<!-- Source EN PDF p.63, block 434 -->

| Параметр | Описание |
|---|---|
| RGB2Y_para | Коэффициенты RGB в Y, 7-разрядная фиксированная точка; целые [0,128], настраиваются. |
| low_bound_pos_bit | Порог яркости для зависимости интенсивности CC от Y пикселя; целое [0,10]. |
| y_alpha_curve | Интенсивность alpha для яркости Y. 1024 означает единичную интенсивность, 0 — отсутствие коррекции; целое [0,1024]. |

<!-- Source EN PDF p.63, block 435 -->

![Рисунок английского исходника, PDF p.63, #435](/docs/rockchip-isp30-color-optimization/assets/en-p63-figure1.webp)

*Рисунок английского исходника, PDF p.63, #435.*

<!-- Source EN PDF p.64, block 436 -->

Рисунок: Y-CcAlpha.

<!-- Source EN PDF p.64, block 437 -->

##### 3.2.2.2 Глобальная коррекция насыщенности

<!-- Source EN PDF p.64, block 438 -->

В узле gain_alphaScale_curve.

<!-- Source EN PDF p.64, block 439 -->

Разным усилениям экспозиции соответствуют разные масштабы интенсивности коррекции, задаваемые параметрами gain_alphaScale_curve.

<!-- Source EN PDF p.64, block 440 -->

| Параметр | Описание |
|---|---|
| gain | Компонент усиления экспозиции gain-scale, дробный, больше 0. |
| scale | Компонент интенсивности коррекции gain-scale, дробный, [0,1]. |

<!-- Source EN PDF p.64, block 441 -->

#### 3.2.3 Параметры автоматической CCM

<!-- Source EN PDF p.64, block 442 -->

В узле TuningPara.

<!-- Source EN PDF p.64, block 443 -->

| Параметр | Описание |
|---|---|
| damp_enable | Сглаживание CCM, 0 или 1; 1 включает функцию. |

<!-- Source EN PDF p.64, block 444 -->

##### 3.2.3.1 Выбор способа вычисления матрицы CCM

<!-- Source EN PDF p.64, block 445 -->

Модуль CCM использует два способа: (1) выбирает параметры CCM источника с минимальным евклидовым расстоянием между стандартным усилением баланса белого и статистическим значением; (2) взвешивает матрицы CCM вероятностями расстояния между стандартным и статистическим усилениями каждого источника. Вероятность расстояния prob вычисляется следующим образом:

![Векторные формулы вероятности расстояния](/docs/rockchip-isp30-color-optimization/assets/en-p64-vector-formulas.webp)

```text
dist = sqrt((Rgain-awbGain[0])^2 * wr + (Bgain-awbGain[1])^2 * wb)
prob = exp(-dist^2 / sigma^2)
```

<!-- Source EN PDF p.64, block 446 -->

Здесь Rgain и Bgain — статистические усиления баланса белого, awbGain — стандартные усиления каждого источника, wr и wb — веса каналов R и B, sigma — стандартное отклонение dist всех источников.

<!-- Source EN PDF p.64, block 447 -->

В узле illu_estim.

<!-- Source EN PDF p.64, block 448 -->

| Параметр | Описание |
|---|---|
| interp_enable | Взвешенное вычисление CCM, 0 или 1; 1 включает. |

<!-- Source EN PDF p.65, block 449 -->

##### 3.2.3.2 Взвешенное вычисление матрицы CCM

<!-- Source EN PDF p.65, block 450 -->

В узле illu_estim.

<!-- Source EN PDF p.65, block 451 -->

| Параметр | Описание |
|---|---|
| default_illu | Имя источника по умолчанию. При равных вероятностях расстояния используются его параметры CCM. |
| weightRB | Вес канала R(G)gain (обозначение R(G) сохранено из оригинала). |
| prob_limit | Нижняя граница вероятности расстояния; источники ниже неё не участвуют в вычислении CCM. |
| frame_no | Число кадров сглаживания. Для взвешивания CCM берётся средняя вероятность расстояния за frame_no кадров. |

<!-- Source EN PDF p.65, block 452 -->

##### 3.2.3.3 Параметры управления выбором CCM

<!-- Source EN PDF p.65, block 453 -->

Параметры источника выбираются автоматически по усилению баланса белого. Для одного источника можно задать CCM с разной насыщенностью sat для разных усилений экспозиции gain.

<!-- Source EN PDF p.65, block 454 -->

В узле aCcmCof.

<!-- Source EN PDF p.65, block 455 -->

| Параметр | Описание |
|---|---|
| name | Имя источника. |
| awbGain | Стандартное усиление баланса белого источника, формируется калибровкой, больше 0. |
| minDist | Порог расстояния усиления баланса белого источника, формируется калибровкой и используется для вероятности расстояния. При dist ниже порога prob источника устанавливается в 1. |
| matrixUsed | CCM. |
| gains | Компонент усиления экспозиции gains-sat, дробный, больше 0. |
| sat | Компонент насыщенности gains-sat, дробный, больше 0. |

<!-- Source EN PDF p.66, block 456 -->

##### 3.2.3.4 Параметры CCM

<!-- Source EN PDF p.66, block 457 -->

| Параметр | Описание |
|---|---|
| Name | Имя CCM. |
| illumination | Имя источника. |
| saturation | Соответствующая насыщенность, формируется калибровкой, не меньше 0. |
| ccMatrix | Матрица цветокоррекции, формируется калибровкой; дробные значения [-8,7.992]. |
| ccOffsets | Смещения RGB, формируются калибровкой, [-4096,4095]. |

<!-- Source EN PDF p.66, block 458 -->

### 3.3 Калибровка CCM

<!-- Source EN PDF p.66, block 459 -->

Выполните калибровку CCM согласно Rockchip_IQ_Tools_Guide_ISP2x_CN.

<!-- Source EN PDF p.66, block 460 -->

#### 3.3.1 Захват данных RAW

<!-- Source EN PDF p.66, block 461 -->

##### 3.3.1.1 Выбор источников для калибровки

<!-- Source EN PDF p.66, block 462 -->

Семь источников с разной цветовой температурой: D50, D65, D75, A, CWF, HZ, TL84.

<!-- Source EN PDF p.66, block 463 -->

##### 3.3.1.2 Этапы захвата

<!-- Source EN PDF p.66, block 464 -->

Шаг 1. Разместите мишень в центре задней стенки светового бокса, обеспечив равномерный свет слева и справа. При высоких требованиях к цвету рядом можно разместить соответствующий образец, например телесного тона, для проверки результата.

<!-- Source EN PDF p.66, block 465 -->

Шаг 2. Настройте экспозицию так, чтобы ни одно поле после gamma не было переэкспонировано. Рекомендуется автоматическая экспозиция.

<!-- Source EN PDF p.66, block 466 -->

Шаг 3. Измените расстояние при съёмке так, чтобы мишень занимала 1/9 кадра.

<!-- Source EN PDF p.66, block 467 -->

#### 3.3.2 Калибровка

<!-- Source EN PDF p.66, block 468 -->

##### 3.3.2.1 Этапы

<!-- Source EN PDF p.66, block 469 -->

Шаг 1. Импорт RAW и выбор 24 цветовых областей описаны в разделе 4.5 «CCM Calibration» документа Rockchip_IQ_Tools_Guide_ISP2x_CN.

<!-- Source EN PDF p.66, block 470 -->

Шаг 2. Настройте параметры калибровки.

<!-- Source EN PDF p.66, block 471 -->

(1) Задайте gamma: выберите кривую, которую будет использовать камера. Поддерживаются Normal, HDR, Night и пользовательская кривая.

<!-- Source EN PDF p.67, block 472 -->

(2) Задайте веса полей в таблице 6×4; положение ячеек соответствует положению полей мишени.

<!-- Source EN PDF p.67, block 473 -->

(3) Нажмите Calibrate для калибровки и получения CCM. Вручную меняйте Saturation на странице Calibration, пока исправленное изображение либо диаграмма цветовых различий в Result не удовлетворит требованиям.

<!-- Source EN PDF p.67, block 474 -->

##### 3.3.2.2 Диаграммы цветовых различий

<!-- Source EN PDF p.67, block 475 -->

Анализируйте отклонённый компонент по направлению и расстоянию относительно стандартного поля на диаграмме:

<!-- Source EN PDF p.67, block 476 -->

(1) Если поле камеры дальше от начала координат, чем идеальное, насыщенность камеры выше идеальной.

<!-- Source EN PDF p.67, block 477 -->

(2) Если поле камеры ближе к началу координат, чем идеальное, насыщенность камеры ниже идеальной.

<!-- Source EN PDF p.67, block 478 -->

Пример:

<!-- Source EN PDF p.67, block 479 -->

![Рисунок английского исходника, PDF p.67, #479](/docs/rockchip-isp30-color-optimization/assets/en-p67-figure1.webp)

*Рисунок английского исходника, PDF p.67, #479.*

<!-- Source EN PDF p.67, block 480 -->

Насыщенность камеры для поля 15 (красного) и поля 14 (зелёного) ниже IDEA, но отклонение относительно небольшое.

<!-- Source EN PDF p.67, block 481 -->

Поле 13 (синее) смещено к пурпурному; человеческое зрение также может воспринимать его пурпурным, поэтому отклонение допустимо.

<!-- Source EN PDF p.67, block 482 -->

Обычно необходимо ограничить отклонения полей 13–15: они приблизительно представляют три основных цвета, комбинациями которых образуются остальные.

<!-- Source EN PDF p.67, block 483 -->

При цветовом сдвиге полей 13–15 либо других важных полей увеличьте их веса, учитывая влияние на отклонения остальных полей.

<!-- Source EN PDF p.68, block 484 -->

##### 3.3.2.3 Замечания

<!-- Source EN PDF p.68, block 485 -->

(1) При выборе 24 цветовых областей не включайте чёрные края полей.

<!-- Source EN PDF p.68, block 486 -->

(2) Изменение gamma может потребовать повторной калибровки CCM, поэтому сначала лучше настроить gamma.

<!-- Source EN PDF p.68, block 487 -->

(3) Неподходящая яркость калибровочного изображения влияет на насыщенность CCM: слишком яркий RAW даёт низкую насыщенность CCM, слишком тёмный — высокую.

<!-- Source EN PDF p.68, block 488 -->

(4) Рекомендуемые объективные показатели приведены ниже, но зависят от проекта; не следует ориентироваться только на них.

<!-- Source EN PDF p.68, block 489 -->

![Рисунок английского исходника, PDF p.68, #489](/docs/rockchip-isp30-color-optimization/assets/en-p68-figure1.webp)

*Рисунок английского исходника, PDF p.68, #489.*

| Источник / применение | Показатель | Рекомендация оригинала |
|---|---|---|
| D65 (внешний) | Насыщенность | 110-120% |
| D65 (внешний) | mean(ΔC) | &lt;10 |
| D65 (внешний) | max(ΔC) | &lt;20 |
| D65 (внешний) | mean(ΔE) | &lt;15 |
| TL84 (только внутренний) | Насыщенность | 110-120% |
| TL84 (только внутренний) | mean(ΔC) | &lt;10 |
| TL84 (только внутренний) | max(ΔC) | &lt;20 |
| TL84 (только внутренний) | mean(ΔE) | &lt;12 |
| Coolwhite (только внутренний) | Насыщенность | 110-125% |
| Coolwhite (только внутренний) | mean(ΔC) | &lt;10 |
| Coolwhite (только внутренний) | max(ΔC) | &lt;20 |
| Coolwhite (только внутренний) | mean(ΔE) | &lt;12 |
| A (только внутренний) | Насыщенность | 110-120% |
| A (только внутренний) | mean(ΔC) | &lt;10 |
| A (только внутренний) | max(ΔC) | &lt;22 |
| A (только внутренний) | mean(ΔE) | &lt;12 |

<!-- Source EN PDF p.68, block 490 -->

### 3.4 Коррекция цвета

<!-- Source EN PDF p.68, block 491 -->

#### 3.4.1 Коррекция общей насыщенности

<!-- Source EN PDF p.68, block 492 -->

##### 3.4.1.1 Настройка gain_alphaScale_curve

<!-- Source EN PDF p.68, block 493 -->

Настраивайте scale в диапазоне [0, 1.0], изменяя итоговую интенсивность цветокоррекции. Меньший scale снижает насыщенность, больший повышает её.

<!-- Source EN PDF p.68, block 494 -->

##### 3.4.1.2 Настройка gains-sat

<!-- Source EN PDF p.68, block 495 -->

Меньший SAT снижает насыщенность, больший повышает её. Для разных источников можно задавать разные параметры.

<!-- Source EN PDF p.68, block 496 -->

##### 3.4.1.3 Добавление CCM высокой насыщенности

<!-- Source EN PDF p.68, block 497 -->

Если максимальные значения первых двух настроек недостаточны, перекалибруйте CCM с большей насыщенностью и установите максимальный sat в gains-sat равным увеличенной насыщенности.

<!-- Source EN PDF p.69, block 498 -->

##### 3.4.1.4 Уменьшение насыщенности тёмных пикселей

<!-- Source EN PDF p.69, block 499 -->

Уменьшение y_alpha_curve снижает насыщенность тёмных пикселей. Последнее значение должно быть 1024, иначе изменится насыщенность пикселей другой яркости.

<!-- Source EN PDF p.69, block 500 -->

#### 3.4.2 Коррекция отдельных цветов

<!-- Source EN PDF p.69, block 501 -->

Если после общей настройки насыщенности цвет не соответствует ожиданиям, попробуйте следующее:

<!-- Source EN PDF p.69, block 502 -->

(1) Для соответствия человеческому зрению сначала проверьте правильность баланса белого.

<!-- Source EN PDF p.69, block 503 -->

(2) Для совпадения с эталонной камерой сначала проверьте совпадение баланса белого.

<!-- Source EN PDF p.69, block 504 -->

(3) Для совпадения с эталонной камерой также проверьте близость яркости.

<!-- Source EN PDF p.69, block 505 -->

(4) Если баланс белого согласован либо правилен, а яркость близка, но цвет всё ещё не устраивает, измените параметры CCM.

<!-- Source EN PDF p.69, block 506 -->

##### 3.4.2.1 Проверка правильности баланса белого

<!-- Source EN PDF p.69, block 507 -->

Главное: имеет ли белый объект цветовой оттенок.

<!-- Source EN PDF p.69, block 508 -->

Методы:

<!-- Source EN PDF p.69, block 509 -->

Визуально проверьте, выглядит ли белый объект в видео белым.

<!-- Source EN PDF p.69, block 510 -->

Захватите изображение и проверьте, сильно ли различаются компоненты R/G/B белого поля.

<!-- Source EN PDF p.69, block 511 -->

##### 3.4.2.2 Согласование баланса белого с эталонной камерой

<!-- Source EN PDF p.69, block 512 -->

(1) Если баланс белого эталонной камеры правилен, а белый объект RK заметно окрашен, сначала исправьте баланс белого соответствующим модулем.

<!-- Source EN PDF p.69, block 513 -->

(2) Если эталонная камера заметно окрашивает белый объект, а баланс RK сравнительно правилен, выясните, вызвано ли это недостатком алгоритма либо иной тональной настройкой. При иной настройке согласуйте оттенок через модуль баланса белого либо приведите изображение эталонной камеры к RK в faststone или подобном инструменте. При недостатке алгоритма увеличьте число белых точек сцены и повторите захват либо также согласуйте оттенок программно.

<!-- Source EN PDF p.69, block 514 -->

(3) Как отличить недостаток алгоритма от цветовых предпочтений эталонной камеры:

<!-- Source EN PDF p.69, block 515 -->

a. Если сцена содержит только белые объекты при подходящей яркости, но эталонная камера даёт оттенок, скорее всего, применена тональная настройка.

<!-- Source EN PDF p.69, block 516 -->

b. В противном случае оригинал относит это к недостатку алгоритма эталонной камеры.

<!-- Source EN PDF p.70, block 517 -->

##### 3.4.2.3 Согласование яркости с эталонной камерой

<!-- Source EN PDF p.70, block 518 -->

(1) Настройте модули AE, Gamma, Dehaze и HDR для близкой яркости; некоторое различие допустимо.

<!-- Source EN PDF p.70, block 519 -->

(2) Либо приведите яркость эталонного изображения к RK с помощью faststone или аналогичного инструмента.

<!-- Source EN PDF p.70, block 520 -->

#### 3.4.3 Настройка CCM

<!-- Source EN PDF p.70, block 521 -->

##### 3.4.3.1 Повторная калибровка CCM инструментом

<!-- Source EN PDF p.70, block 522 -->

Найдите ближайшее к нужному цвету поле 24-полевой мишени, увеличьте его вес и повторно откалибруйте CCM.

<!-- Source EN PDF p.70, block 523 -->

Пример:

<!-- Source EN PDF p.70, block 524 -->

На левой диаграмме ниже отклонения полей 6 и 18 велики. Задайте нейтральным полям 19–24 вес 0, полю 6 — 16, полю 18 — 8. Чтобы ограничить влияние на остальные поля, задайте основным цветам 13–15 вес 8 и телесному полю 2 также вес 8. Правая диаграмма показывает уменьшенное отклонение полей 6 и 18.

<!-- Source EN PDF p.70, block 526 -->

![Рисунок английского исходника, PDF p.70, #526](/docs/rockchip-isp30-color-optimization/assets/en-p70-figure1.webp)

*Рисунок английского исходника, PDF p.70, #526.*

<!-- Source EN PDF p.70, block 527 -->

![Рисунок английского исходника, PDF p.70, #527](/docs/rockchip-isp30-color-optimization/assets/en-p70-figure2.webp)

*Рисунок английского исходника, PDF p.70, #527.*

<!-- Source EN PDF p.70, block 528 -->

##### 3.4.3.2 Ручная настройка CCM

<!-- Source EN PDF p.70, block 529 -->

###### 3.4.3.2.1 Получение RGB RK

<!-- Source EN PDF p.70, block 530 -->

Захватите изображение устройством RK и получите значения RGB.

<!-- Source EN PDF p.70, block 531 -->

###### 3.4.3.2.2 Получение целевых RGB

<!-- Source EN PDF p.70, block 532 -->

(1) При наличии эталонной камеры.

<!-- Source EN PDF p.70, block 533 -->

Получите целевые значения из захвата эталонной камеры, сохраняя близкие к RK яркость и баланс белого.

<!-- Source EN PDF p.71, block 534 -->

(2) Без эталонной камеры.

<!-- Source EN PDF p.71, block 535 -->

Измените интересующий цвет изображения RK в faststone или аналогичном инструменте до желаемого результата.

<!-- Source EN PDF p.71, block 536 -->

![Рисунок английского исходника, PDF p.71, #536](/docs/rockchip-isp30-color-optimization/assets/en-p71-figure1.webp)

*Рисунок английского исходника, PDF p.71, #536.*

<!-- Source EN PDF p.71, block 537 -->

![Рисунок английского исходника, PDF p.71, #537](/assets/localized/figures/en/74d049e6f97d86f85725.webp)

*Рисунок английского исходника, PDF p.71, #537.*

<!-- Source EN PDF p.71, block 538 -->

Например, используйте исправленный компонент B как цель: уменьшите канал B на 17 в fastone; зелёный цвет справа внизу — желаемый.

<!-- Source EN PDF p.71, block 539 -->

![Рисунок английского исходника, PDF p.71, #539](/docs/rockchip-isp30-color-optimization/assets/en-p71-figure3.webp)

*Рисунок английского исходника, PDF p.71, #539.*

<!-- Source EN PDF p.71, block 540 -->

RGB зелёного RK равны 64 85 90, целевые — 65 86 69. Следовательно, уменьшите компонент B через CCM, сближая два зелёных цвета.

<!-- Source EN PDF p.71, block 541 -->

(3) Целевые значения 24-полевой мишени для человеческого зрения:

<!-- Source EN PDF p.72, block 542 -->

![Рисунок английского исходника, PDF p.72, #542](/docs/rockchip-isp30-color-optimization/assets/en-p72-figure1.webp)

*Рисунок английского исходника, PDF p.72, #542.*

| № | Поле | sRGB R | G | B | CIE L* | a* | b* | Тон Манселла | Светлота / насыщенность |
|---|---|---|---|---|---|---|---|---|---|
| 1 | тёмная кожа | 115 | 82 | 68 | 37.986 | 13.555 | 14.059 | 3 YR | 3.7 / 3.2 |
| 2 | светлая кожа | 194 | 150 | 130 | 65.711 | 18.13 | 17.81 | 2.2 YR | 6.47 / 4.1 |
| 3 | голубое небо | 98 | 122 | 157 | 49.927 | -4.88 | -21.925 | 4.3 PB | 4.95 / 5.5 |
| 4 | листва | 87 | 108 | 67 | 43.139 | -13.095 | 21.905 | 6.7 GY | 4.2 / 4.1 |
| 5 | синий цветок | 133 | 128 | 177 | 55.112 | 8.844 | -25.399 | 9.7 PB | 5.47 / 6.7 |
| 6 | сине-зелёный | 103 | 189 | 170 | 70.719 | -33.397 | -0.199 | 2.5 BG | 7 / 6 |
| 7 | оранжевый | 214 | 126 | 44 | 62.661 | 36.067 | 57.096 | 5 YR | 6 / 11 |
| 8 | пурпурно-синий | 80 | 91 | 166 | 40.02 | 10.41 | -45.964 | 7.5 PB | 4 / 10.7 |
| 9 | умеренно-красный | 193 | 90 | 99 | 51.124 | 48.239 | 16.248 | 2.5 R | 5 / 10 |
| 10 | пурпурный | 94 | 60 | 108 | 30.325 | 22.976 | -21.587 | 5 P | 3 / 7 |
| 11 | жёлто-зелёный | 157 | 188 | 64 | 72.532 | -23.709 | 57.255 | 5 GY | 7.1 / 9.1 |
| 12 | оранжево-жёлтый | 224 | 163 | 46 | 71.941 | 19.363 | 67.857 | 10 YR | 7 / 10.5 |
| 13 | синий | 56 | 61 | 150 | 28.778 | 14.179 | -50.297 | 7.5 PB | 2.9 / 12.7 |
| 14 | зелёный | 70 | 148 | 73 | 55.261 | -38.342 | 31.37 | 0.25 G | 5.4 / 8.65 |
| 15 | красный | 175 | 54 | 60 | 42.101 | 53.378 | 28.19 | 5 R | 4 / 12 |
| 16 | жёлтый | 231 | 199 | 31 | 81.733 | 4.039 | 79.819 | 5 Y | 8 / 11.1 |
| 17 | маджента | 187 | 86 | 149 | 51.935 | 49.986 | -14.574 | 2.5 RP | 5 / 12 |
| 18 | циан | 8 | 133 | 161 | 51.038 | -28.631 | -28.638 | 5 B | 5 / 8 |
| 19 | белый (.05*) | 243 | 243 | 242 | 96.539 | -0.425 | 1.186 | N | 9.5 / |
| 20 | нейтральный 8 (.23*) | 200 | 200 | 200 | 81.257 | -0.638 | -0.335 | N | 8 / |
| 21 | нейтральный 6.5 (.44*) | 160 | 160 | 160 | 66.766 | -0.734 | -0.504 | N | 6.5 / |
| 22 | нейтральный 5 (.70*) | 122 | 122 | 121 | 50.867 | -0.153 | -0.27 | N | 5 / |
| 23 | нейтральный 3.5 (1.05*) | 85 | 85 | 85 | 35.656 | -0.421 | -1.231 | N | 3.5 / |
| 24 | чёрный (1.50*) | 52 | 52 | 52 | 20.461 | -0.079 | -0.973 | N | 2 / |

<!-- Source EN PDF p.72, block 543 -->

###### 3.4.3.2.3 Описание настройки CCM

<!-- Source EN PDF p.72, block 544 -->

Сравните текущие и целевые RGB и вручную настройте CCM для их сближения.

<!-- Source EN PDF p.72, block 545 -->

(1) Ограничения настройки CCM.

<!-- Source EN PDF p.72, block 546 -->

Формула матрицы цветокоррекции:

<!-- Source EN PDF p.72, block 547 -->

![Рисунок английского исходника, PDF p.72, #547](/docs/rockchip-isp30-color-optimization/assets/en-p72-figure2.webp)

*Рисунок английского исходника, PDF p.72, #547.*

```text
[R',G',B']^T = [[a11,a12,a13],[a21,a22,a23],[a31,a32,a33]] * [R,G,B]^T
```

<!-- Source EN PDF p.72, block 548 -->

Для сохранения баланса белого параметры должны удовлетворять условиям:

<!-- Source EN PDF p.72, block 549 -->

![Рисунок английского исходника, PDF p.72, #549](/docs/rockchip-isp30-color-optimization/assets/en-p72-figure3.webp)

*Рисунок английского исходника, PDF p.72, #549.*

```text
a_i1 + a_i2 + a_i3 = 1
```

<!-- Source EN PDF p.72, block 550 -->

Каждый канал в основном определяется исходным компонентом того же канала, поэтому должны выполняться условия:

<!-- Source EN PDF p.72, block 551 -->

![Рисунок английского исходника, PDF p.72, #551](/docs/rockchip-isp30-color-optimization/assets/en-p72-figure4.webp)

*Рисунок английского исходника, PDF p.72, #551.*

```text
a_ii >= 1
```

<!-- Source EN PDF p.72, block 552 -->

Также по возможности уменьшайте различия диагональных элементов и делайте недиагональные элементы отрицательными.

<!-- Source EN PDF p.72, block 553 -->

![Рисунок английского исходника, PDF p.72, #553](/docs/rockchip-isp30-color-optimization/assets/en-p72-figure5.webp)

*Рисунок английского исходника, PDF p.72, #553.*

```text
a13
```

<!-- Source EN PDF p.72, block 554 -->

![Рисунок английского исходника, PDF p.72, #554](/docs/rockchip-isp30-color-optimization/assets/en-p72-figure6.webp)

*Рисунок английского исходника, PDF p.72, #554.*

```text
a31
```

<!-- Source EN PDF p.72, block 555 -->

Положительный a13 придаёт пурпурный оттенок насыщенному красному; положительный a31 — насыщенному синему.

<!-- Source EN PDF p.73, block 556 -->

![Рисунок английского исходника, PDF p.73, #556](/docs/rockchip-isp30-color-optimization/assets/en-p73-figure1.webp)

*Рисунок английского исходника, PDF p.73, #556.*

```text
a21
```

<!-- Source EN PDF p.73, block 557 -->

При отрицательном a21 увеличение его модуля уменьшает G исправленного красного, повышая насыщенность красного. При отрицательном a23 увеличение его модуля уменьшает G исправленного синего, повышая насыщенность синего.

<!-- Source EN PDF p.73, block 558 -->

![Рисунок английского исходника, PDF p.73, #558](/docs/rockchip-isp30-color-optimization/assets/en-p73-figure2.webp)

*Рисунок английского исходника, PDF p.73, #558.*

```text
a23
```

<!-- Source EN PDF p.73, block 560 -->

(2) Сводка распространённых цветовых отклонений:

<!-- Source EN PDF p.73, block 561 -->

![Рисунок английского исходника, PDF p.73, #561](/docs/rockchip-isp30-color-optimization/assets/en-p73-figure3.webp)

*Рисунок английского исходника, PDF p.73, #561.*

```text
a13
```

<!-- Source EN PDF p.73, block 562 -->

![Рисунок английского исходника, PDF p.73, #562](/docs/rockchip-isp30-color-optimization/assets/en-p73-figure4.webp)

*Рисунок английского исходника, PDF p.73, #562.*

```text
a31
```

<!-- Source EN PDF p.73, block 563 -->

![Рисунок английского исходника, PDF p.73, #563](/docs/rockchip-isp30-color-optimization/assets/en-p73-figure5.webp)

*Рисунок английского исходника, PDF p.73, #563.*

```text
a13
```

<!-- Source EN PDF p.73, block 564 -->

![Рисунок английского исходника, PDF p.73, #564](/docs/rockchip-isp30-color-optimization/assets/en-p73-figure6.webp)

*Рисунок английского исходника, PDF p.73, #564.*

```text
a31
```

<!-- Source EN PDF p.73, block 565 -->

Если синий (красный) смещён к пурпурному и a13 (a31) положителен, уменьшите R (B), изменив a13 (a31) с малого положительного на меньшее отрицательное значение.

<!-- Source EN PDF p.73, block 566 -->

![Рисунок английского исходника, PDF p.73, #566](/docs/rockchip-isp30-color-optimization/assets/en-p73-figure7.webp)

*Рисунок английского исходника, PDF p.73, #566.*

```text
a23
```

<!-- Source EN PDF p.73, block 567 -->

![Рисунок английского исходника, PDF p.73, #567](/docs/rockchip-isp30-color-optimization/assets/en-p73-figure8.webp)

*Рисунок английского исходника, PDF p.73, #567.*

```text
a21
```

<!-- Source EN PDF p.73, block 568 -->

Если синий (красный) перенасыщен и a23 (a21) отрицателен, увеличьте G, уменьшив модуль a23 (a21).

<!-- Source EN PDF p.73, block 569 -->

![Рисунок английского исходника, PDF p.73, #569](/docs/rockchip-isp30-color-optimization/assets/en-p73-figure9.webp)

*Рисунок английского исходника, PDF p.73, #569.*

```text
a23
```

<!-- Source EN PDF p.73, block 570 -->

![Рисунок английского исходника, PDF p.73, #570](/docs/rockchip-isp30-color-optimization/assets/en-p73-figure10.webp)

*Рисунок английского исходника, PDF p.73, #570.*

```text
a21
```

<!-- Source EN PDF p.73, block 572 -->

![Рисунок английского исходника, PDF p.73, #572](/docs/rockchip-isp30-color-optimization/assets/en-p73-figure11.webp)

*Рисунок английского исходника, PDF p.73, #572.*

```text
a13
```

<!-- Source EN PDF p.73, block 573 -->

![Рисунок английского исходника, PDF p.73, #573](/docs/rockchip-isp30-color-optimization/assets/en-p73-figure12.webp)

*Рисунок английского исходника, PDF p.73, #573.*

```text
a11
```

<!-- Source EN PDF p.73, block 574 -->

![Рисунок английского исходника, PDF p.73, #574](/docs/rockchip-isp30-color-optimization/assets/en-p73-figure13.webp)

*Рисунок английского исходника, PDF p.73, #574.*

```text
a12
```

<!-- Source EN PDF p.73, block 575 -->

При синеватом пурпурном увеличьте R: увеличьте a13 и уменьшите a11 и a12; либо уменьшите B, уменьшив a33 и увеличив a31 и a32.

<!-- Source EN PDF p.73, block 576 -->

![Рисунок английского исходника, PDF p.73, #576](/docs/rockchip-isp30-color-optimization/assets/en-p73-figure14.webp)

*Рисунок английского исходника, PDF p.73, #576.*

```text
a33
```

<!-- Source EN PDF p.73, block 577 -->

![Рисунок английского исходника, PDF p.73, #577](/docs/rockchip-isp30-color-optimization/assets/en-p73-figure15.webp)

*Рисунок английского исходника, PDF p.73, #577.*

```text
a31
```

<!-- Source EN PDF p.73, block 578 -->

![Рисунок английского исходника, PDF p.73, #578](/docs/rockchip-isp30-color-optimization/assets/en-p73-figure16.webp)

*Рисунок английского исходника, PDF p.73, #578.*

```text
a32
```

<!-- Source EN PDF p.73, block 580 -->

![Рисунок английского исходника, PDF p.73, #580](/docs/rockchip-isp30-color-optimization/assets/en-p73-figure17.webp)

*Рисунок английского исходника, PDF p.73, #580.*

```text
a21
```

<!-- Source EN PDF p.73, block 581 -->

![Рисунок английского исходника, PDF p.73, #581](/docs/rockchip-isp30-color-optimization/assets/en-p73-figure18.webp)

*Рисунок английского исходника, PDF p.73, #581.*

```text
a22
```

<!-- Source EN PDF p.73, block 582 -->

При оранжевом оттенке красного уменьшите G: уменьшите a21 и увеличьте a22.

<!-- Source EN PDF p.73, block 583 -->

При желтовато-зелёной коже уменьшите G и увеличьте B: значительно уменьшите a22, увеличьте a23 и подстройте a21; значительно увеличьте a31, уменьшите a32 и подстройте a33.

<!-- Source EN PDF p.73, block 584 -->

![Рисунок английского исходника, PDF p.73, #584](/docs/rockchip-isp30-color-optimization/assets/en-p73-figure19.webp)

*Рисунок английского исходника, PDF p.73, #584.*

```text
a22
```

<!-- Source EN PDF p.73, block 585 -->

![Рисунок английского исходника, PDF p.73, #585](/docs/rockchip-isp30-color-optimization/assets/en-p73-figure20.webp)

*Рисунок английского исходника, PDF p.73, #585.*

```text
a23
```

<!-- Source EN PDF p.73, block 586 -->

![Рисунок английского исходника, PDF p.73, #586](/docs/rockchip-isp30-color-optimization/assets/en-p73-figure21.webp)

*Рисунок английского исходника, PDF p.73, #586.*

```text
a21
```

<!-- Source EN PDF p.73, block 587 -->

![Рисунок английского исходника, PDF p.73, #587](/docs/rockchip-isp30-color-optimization/assets/en-p73-figure22.webp)

*Рисунок английского исходника, PDF p.73, #587.*

```text
a31
```

<!-- Source EN PDF p.73, block 588 -->

![Рисунок английского исходника, PDF p.73, #588](/docs/rockchip-isp30-color-optimization/assets/en-p73-figure23.webp)

*Рисунок английского исходника, PDF p.73, #588.*

```text
a32
```

<!-- Source EN PDF p.73, block 589 -->

![Рисунок английского исходника, PDF p.73, #589](/docs/rockchip-isp30-color-optimization/assets/en-p73-figure24.webp)

*Рисунок английского исходника, PDF p.73, #589.*

```text
a33
```

<!-- Source EN PDF p.73, block 591 -->

###### 3.4.3.2.4 Примеры настройки CCM

<!-- Source EN PDF p.73, block 592 -->

(1) Пример 1: красный смещён к оранжевому.

<!-- Source EN PDF p.73, block 593 -->

![Рисунок английского исходника, PDF p.73, #593](/docs/rockchip-isp30-color-optimization/assets/en-p73-figure25.webp)

*Рисунок английского исходника, PDF p.73, #593.*

<!-- Source EN PDF p.73, block 594 -->

Настройка RGB в faststone показала, что уменьшение G исправляет оранжевый оттенок. Целевые RGB красной пластиковой пластины: [212 63 79].

<!-- Source EN PDF p.74, block 595 -->

![Рисунок английского исходника, PDF p.74, #595](/docs/rockchip-isp30-color-optimization/assets/en-p74-figure1.webp)

*Рисунок английского исходника, PDF p.74, #595.*

<!-- Source EN PDF p.74, block 596 -->

Пластина в красной рамке имеет оранжевый оттенок и RGB = [212, 78, 80]; G повышен относительно цели [212 63 79]. При достаточном опыте можно пропустить получение цели в faststone и непосредственно уменьшить G настройкой CCM.

<!-- Source EN PDF p.74, block 597 -->

![Рисунок английского исходника, PDF p.74, #597](/docs/rockchip-isp30-color-optimization/assets/en-p74-figure2.webp)

*Рисунок английского исходника, PDF p.74, #597.*

```text
G' = a21*R + a22*G + a23*B
```

<!-- Source EN PDF p.74, block 598 -->

,

<!-- Source EN PDF p.74, block 599 -->

![Рисунок английского исходника, PDF p.74, #599](/docs/rockchip-isp30-color-optimization/assets/en-p74-figure3.webp)

*Рисунок английского исходника, PDF p.74, #599.*

```text
[a21,a22,a23] = [-0.2854,1.1496,0.1358]
```

<!-- Source EN PDF p.74, block 600 -->

Исходные коэффициенты коррекции:

<!-- Source EN PDF p.74, block 601 -->

![Рисунок английского исходника, PDF p.74, #601](/docs/rockchip-isp30-color-optimization/assets/en-p74-figure4.webp)

*Рисунок английского исходника, PDF p.74, #601.*

```text
a21
```

<!-- Source EN PDF p.74, block 602 -->

Компонент R красной пластины максимален, поэтому уменьшите a21 и увеличьте модуль a22, соблюдая сумму строки, равную 1.

<!-- Source EN PDF p.74, block 603 -->

![Рисунок английского исходника, PDF p.74, #603](/docs/rockchip-isp30-color-optimization/assets/en-p74-figure5.webp)

*Рисунок английского исходника, PDF p.74, #603.*

```text
a22
```

<!-- Source EN PDF p.74, block 605 -->

![Рисунок английского исходника, PDF p.74, #605](/docs/rockchip-isp30-color-optimization/assets/en-p74-figure6.webp)

*Рисунок английского исходника, PDF p.74, #605.*

```text
[a21,a22,a23] = [-0.385,1.2497,0.1358]
```

<!-- Source EN PDF p.74, block 606 -->

Коэффициенты после настройки:

<!-- Source EN PDF p.74, block 607 -->

![Рисунок английского исходника, PDF p.74, #607](/docs/rockchip-isp30-color-optimization/assets/en-p74-figure7.webp)

*Рисунок английского исходника, PDF p.74, #607.*

<!-- Source EN PDF p.74, block 608 -->

Красная пластина: RGB = [208, 56, 76].

<!-- Source EN PDF p.74, block 609 -->

(2) Пример 2: желтовато-зелёный оттенок кожи.

<!-- Source EN PDF p.75, block 610 -->

![Рисунок английского исходника, PDF p.75, #610](/docs/rockchip-isp30-color-optimization/assets/en-p75-figure1.webp)

*Рисунок английского исходника, PDF p.75, #610.*

<!-- Source EN PDF p.75, block 611 -->

Кожа в красной рамке имеет желтовато-зелёный оттенок, RGB = [216, 174, 124]; G повышен, B понижен.

<!-- Source EN PDF p.75, block 612 -->

![Рисунок английского исходника, PDF p.75, #612](/docs/rockchip-isp30-color-optimization/assets/en-p75-figure2.webp)

*Рисунок английского исходника, PDF p.75, #612.*

```text
[[a21,a22,a23],[a31,a32,a33]] = [[-0.3192,1.6927,-0.3735],[0.0239,-0.5738,1.5499]]
```

<!-- Source EN PDF p.75, block 613 -->

Исходные коэффициенты коррекции:

<!-- Source EN PDF p.75, block 614 -->

![Рисунок английского исходника, PDF p.75, #614](/docs/rockchip-isp30-color-optimization/assets/en-p75-figure4.webp)

*Рисунок английского исходника, PDF p.75, #614.*

```text
a23
```

<!-- Source EN PDF p.75, block 615 -->

![Рисунок английского исходника, PDF p.75, #615](/docs/rockchip-isp30-color-optimization/assets/en-p75-figure3.webp)

*Рисунок английского исходника, PDF p.75, #615.*

```text
a22
```

<!-- Source EN PDF p.75, block 616 -->

![Рисунок английского исходника, PDF p.75, #616](/docs/rockchip-isp30-color-optimization/assets/en-p75-figure5.webp)

*Рисунок английского исходника, PDF p.75, #616.*

```text
a21
```

<!-- Source EN PDF p.75, block 617 -->

Как в примере 1, уменьшите G: значительно уменьшите a22, увеличьте a23 и подстройте a21.

<!-- Source EN PDF p.75, block 618 -->

![Рисунок английского исходника, PDF p.75, #618](/docs/rockchip-isp30-color-optimization/assets/en-p75-figure6.webp)

*Рисунок английского исходника, PDF p.75, #618.*

<!-- Source EN PDF p.75, block 619 -->

Текущий цвет кожи: RGB = [212, 169, 124].

<!-- Source EN PDF p.75, block 620 -->

![Рисунок английского исходника, PDF p.75, #620](/docs/rockchip-isp30-color-optimization/assets/en-p75-figure7.webp)

*Рисунок английского исходника, PDF p.75, #620.*

```text
a31
```

<!-- Source EN PDF p.75, block 621 -->

Для увеличения B при большом R значительно увеличьте a31; чтобы сохранить сумму строки 1, уменьшите a32 и a33.

<!-- Source EN PDF p.75, block 622 -->

![Рисунок английского исходника, PDF p.75, #622](/docs/rockchip-isp30-color-optimization/assets/en-p75-figure8.webp)

*Рисунок английского исходника, PDF p.75, #622.*

```text
a32
```

<!-- Source EN PDF p.75, block 623 -->

![Рисунок английского исходника, PDF p.75, #623](/docs/rockchip-isp30-color-optimization/assets/en-p75-figure9.webp)

*Рисунок английского исходника, PDF p.75, #623.*

```text
a33
```

<!-- Source EN PDF p.75, block 625 -->

![Рисунок английского исходника, PDF p.75, #625](/docs/rockchip-isp30-color-optimization/assets/en-p75-figure10.webp)

*Рисунок английского исходника, PDF p.75, #625.*

<!-- Source EN PDF p.76, block 626 -->

![Рисунок английского исходника, PDF p.76, #626](/docs/rockchip-isp30-color-optimization/assets/en-p76-figure1.webp)

*Рисунок английского исходника, PDF p.76, #626.*

```text
[[a21,a22,a23],[a31,a32,a33]] = [[-0.3004,1.6375,-0.3371],[0.2127,-0.7294,1.5166]]
```

<!-- Source EN PDF p.76, block 627 -->

Коэффициенты после настройки приведены ниже.

<!-- Source EN PDF p.76, block 628 -->

Полученный цвет кожи: RGB = [214, 169, 146].

<!-- Source EN PDF p.76, block 629 -->

## 4 Расширенная коррекция цвета 3DLut

<!-- Source EN PDF p.76, block 630 -->

### 4.1 CCM и 3DLut

<!-- Source EN PDF p.76, block 631 -->

CCM приближает цвет при разных источниках к человеческому зрению; 3DLut изменяет отдельные цвета согласно предпочтениям. Преимущества и недостатки обоих способов:

<!-- Source EN PDF p.76, block 632 -->

|  | CCM | 3DLut |
|---|---|---|
| Преимущества | Естественные переходы цвета, малая вероятность появления шума. | Проще корректировать тон и насыщенность отдельного цвета, не затрагивая остальные. |
| Недостатки | Изменение CCM под предпочтения может затронуть другие непохожие цвета; настройка сложнее. | Малое число отсчётов 9×9×9 может создавать неестественные переходы; изменение значений влияет на интенсивность подавления шума пикселя и вносит шум. |

<!-- Source EN PDF p.76, block 633 -->

Выбор в проекте определяется компромиссом между цветовыми предпочтениями, переходами и шумом.

<!-- Source EN PDF p.76, block 634 -->

### 4.2 Описание функции

<!-- Source EN PDF p.76, block 635 -->

Трёхмерная таблица поиска: 3 dimensional look-up-tables (3DLUT).

<!-- Source EN PDF p.77, block 636 -->

![Рисунок английского исходника, PDF p.77, #636](/docs/rockchip-isp30-color-optimization/assets/en-p77-figure1.webp)

*Рисунок английского исходника, PDF p.77, #636.*

<!-- Source EN PDF p.77, block 637 -->

Рисунок: обходная 3DLUT 9×9×9.

<!-- Source EN PDF p.77, block 638 -->

Любой цвет можно независимо отобразить в другое значение.

<!-- Source EN PDF p.77, block 639 -->

![Рисунок английского исходника, PDF p.77, #639](/docs/rockchip-isp30-color-optimization/assets/en-p77-figure2.webp)

*Рисунок английского исходника, PDF p.77, #639.*

<!-- Source EN PDF p.77, block 640 -->

Рисунок: 3DLUT 9×9×9 с усиленным зелёным.

<!-- Source EN PDF p.77, block 641 -->

Оригинал указывает 3D LUT 9×9×9 для RK1109; значения вне узлов таблицы получают трилинейной интерполяцией.

<!-- Source EN PDF p.78, block 642 -->

### 4.3 Основные параметры

<!-- Source EN PDF p.78, block 643 -->

Параметры находятся в узле lut3d_calib файла IQ json и действуют только в автоматическом режиме.

<!-- Source EN PDF p.78, block 644 -->

#### 4.3.1 Включение и выбор режима

<!-- Source EN PDF p.78, block 645 -->

В узле Common.

<!-- Source EN PDF p.78, block 646 -->

| Параметр | Описание |
|---|---|
| enable | Переключатель 3DLUT, 0 или 1; 1 включает. |
| wbgain_tolerance | Допуск изменения усиления баланса белого 3DLUT. Разность статистических усилений ниже порога означает стабильность 3DLUT; диапазон 0.0-1. |
| gain_tolerance | Допуск изменения усиления экспозиции 3DLUT. Разность статистических усилений ниже порога означает стабильность 3DLUT; диапазон 0.0-1. |

<!-- Source EN PDF p.78, block 647 -->

#### 4.3.2 Параметры автоматической 3DLUT

<!-- Source EN PDF p.78, block 648 -->

В узле ALut3D.

<!-- Source EN PDF p.78, block 649 -->

| Параметр | Описание |
|---|---|
| damp_en | Сглаживание 3DLUT, 0 или 1; 1 включает функцию. |

<!-- Source EN PDF p.78, block 650 -->

##### 4.3.2.1 Параметры 3DLUT

<!-- Source EN PDF p.78, block 651 -->

| Параметр | Описание |
|---|---|
| Name | Имя 3DLUT. |
| awbGain | Соответствующее стандартное усиление баланса белого, формируется калибровкой, больше 0. |
| gain | Компонент усиления экспозиции gain-alpha, дробный, больше 0. |
| alpha | Компонент интенсивности 3DLUT gain-alpha, дробный, больше 0. |
| look_up_table_r | Таблица канала R, [0,1023]. |
| look_up_table_g | Таблица канала G, [0,4095]. |
| look_up_table_b | Таблица канала B, [0,1023]. |

<!-- Source EN PDF p.79, block 652 -->

### 4.4 Калибровка и настройка 3DLUT

<!-- Source EN PDF p.79, block 653 -->

RKISP 3D-LutTool на основе LAB преобразует декартовы координаты A-B (цветовые каналы) в полярные C (насыщенность)-H (тон). Поддерживаются jpg/bmp/png/yuv/nv12. На рисунке 4.4-2 насыщенность в начале O равна 0 и растёт радиально наружу; вращение красной стрелки против часовой стрелки меняет тон. Интерфейс и использование описаны в разделе 2.6 «3D-LUT Tools» документа Rockchip_IQ_Tools_Guide_ISP2x_CN.

<!-- Source EN PDF p.79, block 654 -->

![Рисунок английского исходника, PDF p.79, #654](/docs/rockchip-isp30-color-optimization/assets/en-p79-figure1.webp)

*Рисунок английского исходника, PDF p.79, #654.*

<!-- Source EN PDF p.80, block 655 -->

![Рисунок английского исходника, PDF p.80, #655](/docs/rockchip-isp30-color-optimization/assets/en-p80-figure1.webp)

*Рисунок английского исходника, PDF p.80, #655.*

<!-- Source EN PDF p.80, block 656 -->

Рисунок 4.4-1: повышение насыщенности зелёного.

<!-- Source EN PDF p.81, block 657 -->

![Рисунок английского исходника, PDF p.81, #657](/docs/rockchip-isp30-color-optimization/assets/en-p81-figure1.webp)

*Рисунок английского исходника, PDF p.81, #657.*

<!-- Source EN PDF p.82, block 658 -->

![Рисунок английского исходника, PDF p.82, #658](/docs/rockchip-isp30-color-optimization/assets/en-p82-figure1.webp)

*Рисунок английского исходника, PDF p.82, #658.*

<!-- Source EN PDF p.82, block 659 -->

Рисунок 4.4-2: изменение красного тона.

<!-- Source EN PDF p.82, block 660 -->

#### 4.4.1 Этапы настройки

<!-- Source EN PDF p.82, block 661 -->

1\. Захватите изображение, отключив 3DLUT и последующие модули YNR/SHARP/CNR и другие, чтобы видеть побочные эффекты 3DLUT. Предпочтителен захват yuv.

<!-- Source EN PDF p.82, block 662 -->

2\. Импортируйте изображение согласно разделу 2.6 «3D-LUT Tools» документа Rockchip_IQ_Tools_Guide_ISP2x_CN.

<!-- Source EN PDF p.82, block 663 -->

3\. Сохраните баланс белого: щёлкните правой кнопкой начало координат; превращение точки в квадрат означает фиксацию.

<!-- Source EN PDF p.83, block 664 -->

4\. Щёлкните нужный пиксель изображения справа; его положение отобразится в системе координат слева.

<!-- Source EN PDF p.83, block 665 -->

5\. Перетащите мышью к целевой точке, обеспечив сглаживание соседних точек координатной системы.

<!-- Source EN PDF p.83, block 666 -->

6\. После формирования параметров 3DLUT примените их к сцене с разнообразными цветами и проверьте соответствие ожиданиям.

<!-- Source EN PDF p.83, block 667 -->

##### 4.4.1.1 Примечание

<!-- Source EN PDF p.83, block 668 -->

При настройке модулей перед 3DLUT, особенно влияющей на цвет, необходимо перенастроить 3DLUT.

<!-- Source EN PDF p.83, block 669 -->

##### 4.4.1.2 Пример

<!-- Source EN PDF p.83, block 670 -->

Коррекция цвета лица:

<!-- Source EN PDF p.83, block 671 -->

(1) Выберите Grid Division (8,12,16): большее значение повышает точность. Щёлкните лицо на изображении справа для определения координат слева.

<!-- Source EN PDF p.83, block 672 -->

![Рисунок английского исходника, PDF p.83, #672](/docs/rockchip-isp30-color-optimization/assets/en-p83-figure1.webp)

*Рисунок английского исходника, PDF p.83, #672.*

<!-- Source EN PDF p.83, block 673 -->

(2) При желтовато-зелёном оттенке переместите опорную точку кожи к красному тону и уменьшите насыщенность, как обозначено (1) и (2). Точка (3) слегка изменена для сглаживания.

<!-- Source EN PDF p.84, block 674 -->

![Рисунок английского исходника, PDF p.84, #674](/docs/rockchip-isp30-color-optimization/assets/en-p84-figure1.webp)

*Рисунок английского исходника, PDF p.84, #674.*

<!-- Source EN PDF p.84, block 675 -->

(3) Сравнение результатов:

<!-- Source EN PDF p.84, block 676 -->

![Рисунок английского исходника, PDF p.84, #676](/docs/rockchip-isp30-color-optimization/assets/en-p84-figure2.webp)

*Рисунок английского исходника, PDF p.84, #676.*

{% endraw %}
