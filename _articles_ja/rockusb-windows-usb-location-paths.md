---
title: Windows で同じ名前の Rockchip ボードが二台見えるとき、USB ポートをどう識別するか
description: まず一台でポートの対応表を作り、二台目の RockUSB 機器を接続したときの見え方を確認します。
excerpt: まず一台でポートの対応表を作り、二台目の RockUSB 機器を接続したときの見え方を確認します。
translation_key: rockusb-windows-usb-location-paths
slug: rockusb-windows-usb-location-paths
lang: ja
date: '2026-12-08'
last_modified_at: '2026-12-10'
author: ArmSoM Editorial
category: interfaces
products: []
tags:
- RockUSB
- Windows
- USB
image: /assets/engineering-notes-d-20261208/rockusb-windows-usb-location-paths-en.webp
social_image: /assets/engineering-notes-d-20261208/rockusb-windows-usb-location-paths-en.webp
social_image_alt: 同じホストの二つの作業台を、USB(1)、USB(2) というパス末尾の例で示します。
---

## 一台で基準を作る

同じダウンロードモードのボードは、同じドライバーに割り当てられ、同じ名前で表示されることがあります。作業台 A だけを接続し、デバイスマネージャーのプロパティの詳細で、デバイスインスタンスパスと場所のパスを記録します。前者は列挙されたインスタンス、後者はホストのデバイスツリー上の位置を表します。

## 同じボードを差し替える

書き込みが止まっている状態で A から B へ移動し、二つのプロパティを読み直します。図の USB(1) と USB(2) は末尾の例です。実際の記録には完全なパスを残します。次に二台目を A に挿し、両方のインスタンスをポートと照合します。

![同じホストの二つの作業台を、USB(1)、USB(2) というパス末尾の例で示します。](/assets/engineering-notes-d-20261208/rockusb-windows-usb-location-paths-en.webp)

*同じホストの二つの作業台を、USB(1)、USB(2) というパス末尾の例で示します。*

```powershell
Get-PnpDevice -PresentOnly | Where-Object { $_.InstanceId -like 'USB*' } |
    Select-Object FriendlyName, InstanceId
$id = Read-Host 'InstanceId'
(Get-PnpDeviceProperty -InstanceId $id -KeyName 'DEVPKEY_Device_LocationPaths').Data
```

## 設備変更後の確認

ホスト、ハブ、差込口、インスタンス、基板の管理番号をひと組で記録します。ドックを交換したら対応を取り直します。モード変更時にも再列挙されることがあります。ツールに番号しか出ない場合は一台で対象を再確認してから使います。

配線を担当していない人に表だけで A を特定してもらい、処理停止中に抜いて消える項目を確かめます。予想と違えば、同じ USB 機器の別機能を選んでいなかったか調べます。

**2 枚のボードを差し替えると、何が移動する？**

書き込みを止め、A と B のラベルを付けたボードを入れ替えます。完全な場所のパスが同じ差込口に残り、ラベルだけがボードとともに移動すれば、作業台はパスで選び、個体はラベルで記録できます。ハブを交換したら同じ試験を繰り返します。

## 技術資料と関連記事

- [Microsoft · DEVPKEY_Device_LocationPaths](https://learn.microsoft.com/en-us/windows-hardware/drivers/install/devpkey-device-locationpaths)
- [Microsoft · Get-PnpDeviceProperty](https://learn.microsoft.com/en-us/powershell/module/pnpdevice/get-pnpdeviceproperty?view=windowsserver2025-ps)
- [Rockchip Driver Assistant 導入後も RKDevTool がボードを検出しないときの確認方法](/ja/articles/rockusb-windows-setupapi-log/)
