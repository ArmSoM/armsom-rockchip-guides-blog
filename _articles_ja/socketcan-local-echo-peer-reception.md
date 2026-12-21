---
title: SocketCAN で自分の CAN FD フレームが見えたとき、相手機器での受信をどう確かめるか
description: 二台の開発用ボードで送信要求、ローカルエコー、相手アプリの読み取りを連番で照合します。
excerpt: 二台の開発用ボードで送信要求、ローカルエコー、相手アプリの読み取りを連番で照合します。
translation_key: socketcan-local-echo-peer-reception
slug: socketcan-local-echo-peer-reception
lang: ja
date: '2026-12-08'
last_modified_at: '2026-12-10'
author: ArmSoM Editorial
category: interfaces
products: []
tags:
- SocketCAN
- CAN FD
- Linux
image: /assets/engineering-notes-d-20261208/socketcan-local-echo-peer-reception-en.webp
social_image: /assets/engineering-notes-d-20261208/socketcan-local-echo-peer-reception-en.webp
social_image_alt: 送信側には三つ見えますが、相手アプリの記録では 42 が欠けています。
---

## 同一ホストの二つのソケット

一方の CAN_RAW ソケットで送信し、もう一方で同じインターフェースを監視します。通常はローカルループバックが有効で、監視側に自ホストの送信が見えます。送信ソケット自身が受信する機能は別の設定で、既定では無効です。記録にホスト名、インターフェース、役割を添えます。

## BRS と ACK の範囲

BRS は CAN FD のデータフェーズでビットレートを切り替える指定です。ローカルでこのフラグが見えても特定の相手が受けたとは分かりません。通常のバスにおける ACK はあるノードによる確認で、相手アプリの読み取りまでは示しません。仮想 CAN や内部ループバックでは実配線を検証できません。

![送信側には三つ見えますが、相手アプリの記録では 42 が欠けています。](/assets/engineering-notes-d-20261208/socketcan-local-echo-peer-reception-en.webp)

*送信側には三つ見えますが、相手アプリの記録では 42 が欠けています。*

```bash
ip -details -statistics link show can0
candump can0
```

## 連番で照合する

隔離した二台の開発台で合意済みのテスト ID を使います。送信側で 41、42、43、相手アプリで 41、43 なら、相手のフィルター、受信キュー、ログの取りこぼしを調べます。両側の状態を控え、時計が同期していなければ連番を先に照合します。

相手側の candump とアプリログを別に保存します。相手の candump に 42 がありアプリにはなければ、アプリのソケットフィルターと読み取り間隔を先に調べます。調査範囲を受信ホスト内に絞れます。

**受信側から「42 番が抜けた」と言われたら、最初に比べるログは？**

同じ試験の連番で、受信ボードの candump とアプリのログを突き合わせます。両方に 42 がなければ受信側で未観測と記録し、双方の収録区間とフィルターを確認します。アプリだけにない場合は受信キューと読み出し処理を調べます。

## 技術資料と関連記事

- [Linux · SocketCAN](https://docs.kernel.org/networking/can.html)
- [linux-can · can-utils](https://github.com/linux-can/can-utils)
- [CSS Electronics · CAN frame and ACK](https://www.csselectronics.com/pages/can-bus-simple-intro-tutorial)
- [Rockchip CAN FD: DTS、SocketCAN、BRS、および TDC ガイド](/ja/articles/032-rockchip-can-fd/)
