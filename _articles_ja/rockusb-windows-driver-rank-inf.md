---
title: Rockchip Driver Assistant 更新後も古いドライバーが使われる理由
description: 接続中の RockUSB デバイスに割り当てられた INF を確認します。Windows はランクを優先し、同じランクなら日付とバージョンで選びます。
excerpt: 接続中の RockUSB デバイスに割り当てられた INF を確認します。Windows はランクを優先し、同じランクなら日付とバージョンで選びます。
translation_key: rockusb-windows-driver-rank-inf
slug: rockusb-windows-driver-rank-inf
lang: ja
date: '2026-12-14'
author: ArmSoM Editorial
category: interfaces
products: []
tags:
- RockUSB
- Windows
- PnPUtil
image: /assets/engineering-notes-e-20261214/rockusb-windows-driver-rank-inf-en.webp
social_image: /assets/engineering-notes-e-20261214/rockusb-windows-driver-rank-inf-en.webp
social_image_alt: この例ではランク値の小さい旧パッケージが選ばれます。
---

## 対象のデバイスを一つに絞る

ボードのダウンロードモードを固定し、デバイス マネージャーの「詳細」からデバイス インスタンス パスをコピーします。Windows 10 バージョン 2004 以降で管理者の端末を開き、下の入力欄に貼り付けます。最初の一覧はサードパーティー製パッケージ全体、次の一覧は対象デバイスの候補です。

```powershell
pnputil /enum-drivers
$id = Read-Host 'Device instance path'
pnputil /enum-devices /instanceid "$id" /drivers
```

## 二つの OEM 番号を比較する

`oem14.inf` と `oem37.inf` があり、後者の日付が新しくても、前者のランク値が小さければ前者が選ばれます。図の値は順位の説明用です。調査記録には元の 16 進数を残します。

![この例ではランク値の小さい旧パッケージが選ばれます。](/assets/engineering-notes-e-20261214/rockusb-windows-driver-rank-inf-en.webp)

*この例ではランク値の小さい旧パッケージが選ばれます。*

## ボードとバージョンをひも付ける

「ドライバー」の提供元、日付、バージョンと「詳細」の INF 名をインスタンス パスと同じ行に記録します。新しいパッケージが候補に出なければハードウェア ID、システムのアーキテクチャ、動作モードを照合します。

まず新しい INF がストアにあるか、次にインスタンスと一致するか、最後に順位を確認します。最初で止まればインストールログ、次で止まればハードウェア ID を調べます。適用を確かめたら RKDevTool で認識をテストします。

**別の PC の `oem14.inf` も同じもの？**

この番号は PC ごとに割り当てられます。作業台をまたいで比較するときは元の INF 名、提供元、日付、バージョンを使い、正常な PC の記録を基準にします。

## 技術資料と関連記事

- [Rockchip Driver Assistant 導入後も RKDevTool がボードを検出しないときの確認方法](/ja/articles/rockusb-windows-setupapi-log/)
- [DriverAssitant 5.13:WindowsにRockusbおよびADBのドライバーを取付けて下さい](/ja/articles/rockchip-tool-driver-assistant/)
- [Microsoft · Driver selection](https://learn.microsoft.com/en-us/windows-hardware/drivers/install/overview-of-the-driver-selection-process)
- [Microsoft · PnPUtil](https://learn.microsoft.com/en-us/windows-hardware/drivers/devtest/pnputil-command-syntax)
