---
title: "SDDiskTool の書き込み完了後、Rockchip ボードの更新をどう確認するか"
description: "更新前後のビルド ID、書き込み先、SD カードを抜いた状態でのコールドブートを記録してアップグレードカードを検収します。"
excerpt: "更新前後のビルド ID、書き込み先、SD カードを抜いた状態でのコールドブートを記録してアップグレードカードを検収します。"
translation_key: "sddisktool-upgrade-card-handoff"
slug: "sddisktool-upgrade-card-handoff"
lang: "ja"
date: "2026-12-08"
author: "ArmSoM"
category: "linux"
products: []
tags: ["SDDiskTool", "Rockchip", "ファームウェア", "工場試験"]
image: "/assets/guides-20261208/sd-upgrade-en.webp"
social_image: "/assets/guides-20261208/sd-upgrade-en.webp"
social_image_alt: "SD 更新カードの作成と取り外し後のビルド確認"
---

SDDiskTool の成功表示で分かるのは PC 側のカード作成結果です。納品時には、カードを抜いて電源を入れ直しても予定のファームウェアが起動するかを確認します。挿入時に内蔵ストレージを書き換えるカードなら、出荷前に検収手順を決めておきます。

![SD 更新カードの作成と取り外し後のビルド確認](/assets/guides-20261208/sd-upgrade-en.webp)

## 用途別にカードを明記する

| ツールのモード | 想定する動作 | 残す記録 |
| --- | --- | --- |
| SD Boot | 対応するシステムをカードから起動 | カードイメージの ID と取り外し後に期待する動作 |
| Upgrade Firmware | 製品の更新手順で対象ストレージに書き込み | 新旧ビルド、完了の合図、カードを抜いた後の結果 |
| PCBA Test | 対応する工場試験環境を起動 | 治具の版、試験項目、結果 |

対象ボードと BSP のマニュアルで対応モードを確認します。ツールの版、ファームウェアの完全なファイル名、配布元のチェックサムを保存します。毎回 `update.img` という名前なら、Windows で `Get-FileHash -Algorithm SHA256 .\update.img` を実行して公表値と照合します。 [ArmSoM の SDDiskTool 配布先](https://github.com/ArmSoM/rockchip-tools/tree/main/downloads/sd-disk-tool) · [SDDiskTool のモード](/ja/articles/rockchip-tool-sd-disk-tool/)

## 新旧を区別できるビルド ID を選ぶ

消去可能なテスト機を使い、基板リビジョン、現在のビルド、保持するデータ、復旧手段を記録します。Android はビルドごとの識別値が異なる場合に `adb shell getprop ro.build.fingerprint` が使えます。Linux で新旧の `/etc/os-release` が同じ場合は、製品独自のリリース ID や特定パッケージの版を使います。起動ロゴだけでは識別できないことがあります。

## 三つの時点で記録を取る

1. 挿入前に旧ビルドの ID を読み、シリアルコンソールを接続し、保持対象のテストデータをバックアップします。
2. 更新中は書き込み先と、マニュアルで指定された完了の合図を記録します。書き込みが終わるまで給電を続けます。
3. 指示どおりに終了してカードを抜き、コールドブートして ID を再読します。新版固有の機能と保持対象の設定も確認します。

カードありの場合だけ新版になるときは、モード、起動ログ、実際の書き込み先を照合します。カードなしの初回起動に失敗したら、そのログを先に保存します。すぐに再作成するとパーティション構成や起動順を示す手掛かりを失うことがあります。
