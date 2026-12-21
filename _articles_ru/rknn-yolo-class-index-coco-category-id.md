---
title: RKNN рисует рамку верно. Почему оценка COCO относит её к другому классу?
description: Проследите одну детекцию от выхода модели до подписи на экране и идентификатора в JSON.
excerpt: Проследите одну детекцию от выхода модели до подписи на экране и идентификатора в JSON.
translation_key: rknn-yolo-class-index-coco-category-id
slug: rknn-yolo-class-index-coco-category-id
lang: ru
date: '2026-12-08'
last_modified_at: '2026-12-10'
author: ArmSoM Editorial
category: ai
products: []
tags:
- RKNN
- YOLOv8
- COCO
image: /assets/engineering-notes-d-20261208/rknn-yolo-class-index-coco-category-id-en.webp
social_image: /assets/engineering-notes-d-20261208/rknn-yolo-class-index-coco-category-id-en.webp
social_image_alt: Индекс 11 означает stop sign; после пропуска 12 ему соответствует ID 13.
---

## Три значения для одной рамки

Зафиксируйте изображение и модель на плате ArmSoM. Запишите индекс класса с нуля, подпись из таблицы приложения и category_id, переданный при оценке. Координаты и уверенность могут совпадать, а неверный идентификатор заставит оценщик искать объект другого класса.

## Проверьте пропуск в нумерации

В примере YOLOv8 из Rockchip Model Zoo индекс 0 означает person, его идентификатор в COCO равен 1. Для проверки возьмите также индекс 11. Это stop sign с идентификатором 13. Прибавление единицы даёт ошибочное значение 12. На одном классе person такой дефект незаметен.

![Индекс 11 означает stop sign; после пропуска 12 ему соответствует ID 13.](/assets/engineering-notes-d-20261208/rknn-yolo-class-index-coco-category-id-en.webp)

*Индекс 11 означает stop sign; после пропуска 12 ему соответствует ID 13.*

```python
category_by_index = {0: 1, 10: 11, 11: 13}
for index in (0, 10, 11):
    print(index, category_by_index[index])
assert category_by_index[11] == 13
```

## Версионируйте таблицу

Храните порядок классов при обучении и таблицу категорий датасета вместе с моделью. Сравните фактический JSON для соседних классов и класса после пропуска. Если ошибается и подпись на экране, проверьте порядок меток. Если расходится только оценка, начните с экспортёра.

В собственном наборе с тремя классами ID могут быть 2, 7 и 19. Сопоставьте их явно в порядке обучения. Индекс за пределами числа классов — повод проверить версии модели и таблицы до оценки.

**На экране написано «stop sign». Зачем смотреть JSON?**

Возьмите снимок с одним знаком STOP. Для одной и той же рамки выпишите индекс, подпись и ID из JSON. При стандартном порядке 80 классов COCO тройка «11, stop sign, 11» указывает на ошибку преобразования при экспорте. Исправьте последний ID на 13 и повторите проверку на том же снимке.

## Источники и дополнительные материалы

- [Rockchip Model Zoo · YOLOv8](https://github.com/airockchip/rknn_model_zoo/blob/main/examples/yolov8/python/yolov8.py)
- [Почему детекция RKNN исчезает на пороге INT8](/ru/articles/rknn-int8-score-threshold-boundary/)
