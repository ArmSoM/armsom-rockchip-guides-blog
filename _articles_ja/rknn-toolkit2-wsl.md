---
title: インストール、ボード接続、トラブルシューティング:WSLのRKNN-Toolkit2:インストール、ボード接続、トラブルシューティング
description: 完全なWSLのセットアップ、イーサネット/USBの板関係、adbkitおよび元の命令とのlibGL.so.1のトラブルシューティング。
excerpt: 完全なWSLのセットアップ、イーサネット/USBの板関係、adbkitおよび元の命令とのlibGL.so.1のトラブルシューティング。
translation_key: rknn-toolkit2-wsl
slug: rknn-toolkit2-wsl
lang: ja
date: '2026-10-28'
author: ArmSoM 編集部 · Rockchip 資料に基づく
category: ai
products: []
reference_products:
- CM7S
- Sige7S
- Sige7
- AIM7
- LM7
- W3
- Sige5
- CM5
- AIM5
- Sige3
- CM3
- AIM3
tags:
- Rockchip
- RKNN
- ツールキット2
- Linux
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

ArmSoMプラットフォームは、CM7S / Sige7S(RK3588S)、Sige7 / AIM7 / LM7 / W3(RK3588)、Sige5 / CM5 / AIM5(RK3576)、および関連するRK3568プラットフォームの評価のためのリファレンスです。 ボードOS、NPUドライバ、SDK、ランタイム、ツールキット2にマッチします。 本記事では、特定のBSP/kernelの組み合わせやArmSoMハードウェアテストが検証されていない。 ソースの検証ステートメントは、元の環境のみを参照します。

ソース:ローカルリポジトリの中国と英語WSL Markdownファイル、独立したバージョンや数字はありません。 それぞれのオリジナルは、独自のコマンドとプレースホルダーを保持します。ロシア語とドイツ語は英語のファイルに従います。 最後のコードブロックの「1」と「2」は、実行可能コマンドではなく、元のステップラベルです。 インストール後に adbkit コマンドの可用性と、 libgl1-mesa-glx パッケージをシステムに検証します。

[ArmSoM Docs](https://docs.armsom.org/)・[Rockchipソース](https://github.com/airockchip/rknn-toolkit2/tree/master/doc)

{% raw %}

# RKNN-ToolKit2 を WSL で使用

## 1. . Windows のホストに WSL をインストールする {#1-installing-wsl-on-windows-host}
- WSL: https://learn.microsoft.com/en-us/windows/wsl/install をインストールするには、次のリンクを参照することができます。

## 2. . WSL で RKNN-Toolkit2 を使用する {#2-using-rknn-toolkit2-in-wsl}
1. WSL に RKNN-Toolkit2 の環境を構築する手順は、[《Rockchip_RKNPU_Quick_Start》](https://github.com/airockchip/rknn-toolkit2/blob/master/doc/) を参照してください。
2. WSL でのモデル変換、量子化などの操作は、[《Rockchip_RKNPU_User_Guide》](https://github.com/airockchip/rknn-toolkit2/blob/master/doc/) を参照してください。

## 3. . WSL のボードデバッギングに RKNN-Toolkit2 を使用する {#3-using-rknn-toolkit2-for-board-debugging-in-wsl}

### 3.1. . WSLターミナルにadbをインストールする {#31-installing-adb-in-wsl-terminal}
```
sudo apt update
sudo apt install adb
```

### 3.2 WSLでデバイスを接続する {#32-connecting-the-device-in-wsl}
イーサネットまたはUSBを介してデバイスを接続する選択できます。

#### 3.2.1 イーサネット接続 {#321-ethernet-connection}
```
# 1. Connect the device using Ethernet cable.

# 2. In WSL, use adb connect to connect to the device.
adb connect <IP address:port>
```
`IP address`は、ボードのIPアドレスです。


#### 3.2.2 USB接続 {#322-usb-connection}
```
# 1. Connect the device to Windows via USB.

# 2. Use the adbkit tool in Windows to convert USB to TCP.
npm install --save adbkit
adbkit usb-device-to-tcp <device_id> -p <port>

# Note: Configure WSL to access Windows network.

# 3. In WSL, use adb connect to connect to the device.
adb connect <IP address:port>
```
- `device_id`は、Windowsで`adb devices`コマンドを実行することで取得できます(Windowsにインストールする必要があります)。
- `IP address`はWindowsのホストのIPアドレスです。

### 3.3 RKNN-Toolkit2 を使用してボードのデバッグ {#33-using-rknn-toolkit2-for-board-debugging}
WSL からのボード上での推論、精度分析などの操作は、[《Rockchip_RKNPU_User_Guide》](https://github.com/airockchip/rknn-toolkit2/blob/master/doc/) を参照してください。



## 注意事項 {#notes}
1. 動作確認されているUbuntuバージョン22.04でWSL2をインストールすることを推奨します(他のバージョンは理論的に実行可能ではなくテストされていない)。
2. 「ImportError: libGL.so.1: 共有オブジェクトファイルを開くことができません: WSLでRKNN-ToolKit2を使用している間、そのようなファイルやディレクトリなし」エラーは、次のコードを実行して解決します。
```
1. Install the required library:
sudo apt update
sudo apt install libgl1-mesa-glx

2. Set the environment variable:
echo 'export LD_LIBRARY_PATH=/usr/lib/x86_64-linux-gnu/mesa' >> ~/.bashrc
source ~/.bashrc
```

{% endraw %}
