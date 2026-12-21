---
title: RKNN の検出枠は正しいのに COCO 評価のクラスがずれる理由
description: 一つの検出枠について、モデルのクラス番号、画面のラベル、評価用 JSON の ID を追跡します。
excerpt: 一つの検出枠について、モデルのクラス番号、画面のラベル、評価用 JSON の ID を追跡します。
translation_key: rknn-yolo-class-index-coco-category-id
slug: rknn-yolo-class-index-coco-category-id
lang: ja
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
social_image_alt: 添字 11 の stop sign は欠番 12 をまたいで COCO ID 13 に対応します。
---

## 三つの値を記録する

ArmSoM ボードで入力画像とモデルを固定し、分類出力のゼロ始まりのインデックス、表示用のラベル、評価ファイルに書いた category_id を記録します。座標と信頼度が同じでも、最後の ID が違うと評価側は別のカテゴリの物体と照合します。

## 欠番をまたぐクラスで試す

Rockchip Model Zoo の YOLOv8 COCO 例では、インデックス 0 は person でカテゴリ ID は 1 です。インデックス 11 も確認します。これは stop sign で評価用 ID は 13 です。一律に 1 を足すと 12 となり、person だけのテストではこのずれを見落とします。

![添字 11 の stop sign は欠番 12 をまたいで COCO ID 13 に対応します。](/assets/engineering-notes-d-20261208/rknn-yolo-class-index-coco-category-id-en.webp)

*添字 11 の stop sign は欠番 12 をまたいで COCO ID 13 に対応します。*

```python
category_by_index = {0: 1, 10: 11, 11: 13}
for index in (0, 10, 11):
    print(index, category_by_index[index])
assert category_by_index[11] == 13
```

## モデルと一緒に配布するもの

学習時のクラス順序と評価データセットのカテゴリ表を保存します。隣り合う二クラスと欠番の直後のクラスを選び、実際の JSON と照合します。画面表示もずれていればラベル順を、評価だけがずれていればエクスポート処理を先に調べます。

独自の三クラスの ID が 2、7、19 でも、学習順に明示的に対応付けられます。出力の添字がクラス数を超えたら記録し、評価を採用する前にモデルと表の版を確認します。

**画面に stop sign と出ているのに、なぜ JSON も見る？**

停止標識が一つだけ写った画像で、同じ枠の添字、表示名、出力 ID を記録します。標準の COCO 80 クラス順で「11、stop sign、11」と並んだら、JSON 出力時の対応表を確認します。末尾が 13 になるように直し、同じ画像で再評価します。

## 技術資料と関連記事

- [Rockchip Model Zoo · YOLOv8](https://github.com/airockchip/rknn_model_zoo/blob/main/examples/yolov8/python/yolov8.py)
- [RKNN の INT8 検出がしきい値付近で消える理由を確かめる](/ja/articles/rknn-int8-score-threshold-boundary/)
