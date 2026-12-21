---
title: "ArmSoM AIM7 の 4 カメラ同時プレビューでフレーム同期を確かめる"
description: "全カメラに映る共通イベント、V4L2 のタイムスタンプ、被写体の速度から決めた許容差を使って時刻のずれを評価します。"
excerpt: "全カメラに映る共通イベント、V4L2 のタイムスタンプ、被写体の速度から決めた許容差を使って時刻のずれを評価します。"
translation_key: "aim7-camera-frame-timestamps"
slug: "aim7-camera-frame-timestamps"
lang: "ja"
date: "2026-12-08"
author: "ArmSoM"
category: "interfaces"
products: ["AIM7"]
tags: ["AIM7", "RK3588", "V4L2", "カメラ同期"]
image: "/assets/armsom-aim7-four-camera-preview/demo-still.webp"
social_image: "/assets/armsom-aim7-four-camera-preview/demo-still.webp"
social_image_alt: "AIM7 と AIM-IO の 4 カメラ同時プレビュー"
---

ArmSoM の AIM7 と AIM-IO のデモは、IMX219 が 2 台、OV13850 が 2 台の映像を同時に表示します。四つの作業場所を見守る用途なら全景の確認で足りる場合があります。動く部品の計測では、各視点の露光時刻が十分近いことも必要です。用途ごとに合格条件を決めます。 [AIM7 ボード資料](https://docs.armsom.org/armsom-aim7)


![AIM7 と AIM-IO の 4 カメラ同時プレビュー](/assets/armsom-aim7-four-camera-preview/demo-still.webp)

## 全カメラの視野に同じイベントを入れる

四つのカメラを同じ点滅光源や移動ターゲットに向けます。解像度、要求フレームレート、露光条件を固定し、それぞれのフレームと取得時のメタデータを保存します。画面の分割表示は配線や向きの確認に役立ちますが、画面更新やアプリのキューの遅延も加わります。

各ストリームについてシーケンス番号、V4L2 のタイムスタンプ、クロックの種類、タイムスタンプの取得位置を示すフラグを残します。ドライバーによって記録時点が異なるので、差を計算する前に比較可能な基準かを確かめます。確認できなければ共通のイベントでフレームを対応付け、不確かさをフレーム単位で示します。 [V4L2 バッファの仕様](https://docs.kernel.org/userspace-api/media/v4l/buffer.html)

## 移動量から時間の許容差を決める

毎秒 0.5 メートルで動く部品は 20 ミリ秒で 10 ミリメートル進みます。対象の最大速度と許容位置誤差を当てはめ、時間差の目安を決めます。15 fps の映像ではフレーム間隔は約 67 ミリ秒です。最も近いフレームを対応付けるだけでミリ秒単位の同期を証明することはできません。

## 観測パターンに合わせて調べる

特定のストリームだけ番号が飛ぶならバッファ、キャプチャースレッド、記録速度を確認します。時間差が徐々に増えるならクロック、タイムスタンプの位置、フレーム周期を確認します。記録時刻が近いのに動く輪郭がずれる場合は露光、ローリングシャッター、校正を調べます。ハードウェア同期にはセンサーとキャリアボードのトリガー配線、ドライバーの対応が必要です。撮影モード、動きの条件、時間差の分布、合格上限を結果と一緒に残します。 [ArmSoM の 4 カメラ実演](/ja/articles/armsom-aim7-four-camera-preview/)
