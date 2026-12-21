---
title: Raspberry Pi Zero 2 W のカメラに画像認識を加えるとき、NPU は必要か
description: ドアカメラが 10 秒ごとに写真を撮ることと、1 秒ごとに 10 フレームの中に誰かがいるかどうかを判断することは、2 つの異なるプロジェクトです。
excerpt: ドアカメラが 10 秒ごとに写真を撮ることと、1 秒ごとに 10 フレームの中に誰かがいるかどうかを判断することは、2 つの異なるプロジェクトです。 Raspberry Pi Zero 2 W 上のプログラムを NPU を備えた ArmSoM に移行するかどうかを評価する場合、まず、イベントを確認するまでにどれくらいの時間がかかるか、およびアクションの見逃しが許容される時間はどれくらいかを書き留めます。
translation_key: pi-zero-camera-event-budget
slug: pi-zero-camera-event-budget
lang: ja
date: '2026-12-03'
author: ArmSoM
category: ai
products:
- Sige5
tags:
- Raspberry Pi
- Sige5
- RK3576
image: /assets/rk3576/sige5.webp
---

Raspberry Pi Zero 2 W 上のプログラムを NPU を備えた ArmSoM に移行するかどうかを評価する場合、まず、イベントを確認するまでにどれくらいの時間がかかるか、およびアクションの見逃しが許容される時間はどれくらいかを書き留めます。

## まずイベントから通知までの時間を測定します

取得、スケーリング、推論、およびメッセージ送信時に同じクロックからタイムスタンプを記録する。日中、低照度、ネットワークの一時的な中断中に 3 つのビデオを保持します。推論が総遅延のごく一部のみを占め、ネットワークの再試行またはフレーム キューイングが優先される場合、NPU への切り替えによってもたらされる改善は限定的になります。

## 同じ動画を使った試算

カメラが 25 フレーム/秒を出力し、アプリケーションは 5 フレームごとにのみ分析し、2 つの観測値の間隔は約 200 ミリ秒であると仮定します。たとえ推論が瞬時に行われたとしても、わずか 100 ミリ秒の間に発生したアクションは見逃される可能性があります。サンプリング周波数を上げることと処理時間を短縮することにより、それぞれ異なる問題が解決されます。

## 移植するかどうかを決定する

Sige5 候補ソリューションに対して同じ入力サイズとフレーム取得戦略を使用し、検出ミスの数とイベント遅延の高分位数を記録します。カメラドライバ、機種変換、電源も移行コストに含まれており、実際のドアシーンに合わせた調達判断が可能です。

## ボードの技術資料

![ArmSoM Sige5](/assets/rk3576/sige5.webp)

- [ArmSoM Sige5 · ハードウェアとインターフェースの手引き](https://docs.armsom.org/ja/armsom-sige5) · [Sige5 · 製品ページ](https://www.armsom.org/sige5)
- [Raspberry Pi カメラ ソフトウェアと接続手順](https://www.raspberrypi.com/documentation/accessories/camera-software.html)
- [Rockchip RKNN Model Zoo](https://github.com/airockchip/rknn_model_zoo)
- [Raspberry Pi Zero 2 W 製品仕様](https://www.raspberrypi.com/products/raspberry-pi-zero-2-w/)

## 関連する記事

- [Rockchip NPU が 30 FPS でも表示が遅れる理由](/ja/articles/rockchip-npu-fps-latency-queue/)
- [Orange Pi Zero 3 の画像認識を RKNN に移すとき、既存コードのどこを残せるか](/ja/articles/orange-pi-zero3-h618-rknn-decision/)
