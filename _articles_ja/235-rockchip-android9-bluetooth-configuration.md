---
title: Rockchipのアンドロイド9.0 Bluetoothの設定
description: RockchipAndroid 9.0 Bluetoothの構成 — V1.0.0
excerpt: Rockchipのアンドロイド9.0 Bluetoothの設定
translation_key: 235-rockchip-android9-bluetooth-configuration
slug: 235-rockchip-android9-bluetooth-configuration
lang: ja
date: '2026-10-26'
author: ArmSoM 編集部 · Rockchip 資料に基づく
category: android
products: []
tags:
- ArmSoM
- Rockchip
- アンドロイド
- ブルートゥース
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

# Rockchipのアンドロイド9.0 Bluetoothの設定

中国語V1.0ソースの7ページ4〜7のテクニカルページからの完全な構成とトラブルシューティングテキスト(2018-11-16)。 そのタイトルは、Android 9.0が、その目的の段落はAndroid 8.1を言います。 どちらも、現在の互換性保証ではなく、歴史的ソースの主張として保持されます。 中国語の元のみが存在し、英語の元図はありません。 技術的な体は画像やテーブルはありません。 DTS とコマンドは編集可能です。 カバー、リビジョン、内容、繰り返しヘッダー/フッターは省略されます。 コマンド、ファームウェアの変更、ハードウェアテストは行いません。

監査:ページ分割BT DTSとレイアウトは、リブットパスとスヌーププロパティでラップします。 元の32k、GPIO、ポート、プロパティ、コードのスペルを保持します。 ソースの pinctrl DTS は、不完全な括弧/セミコロンを持っています。これらは推測されません。 ご使用前に、実際のソースとハードウェアを確認してください。 電源コマンドは、認定されたデバイスのみで使用できます。 ログは通信やデバイス情報を明示することができます。アクセス制限、デバッグ後にログの無効化、不要なログを削除できます。

<!-- source:cn p4 unit:0 -->

## 1 目的 {#1-purpose}

<!-- source:cn p4 unit:1 -->

Android 8.1および関連する予防措置に関する自動BTの互換性を説明します。 このドキュメントの完全自動互換性の指示に従って構築されたファームウェアは、対応するBTモジュールをサポートしています。1つのファームウェアイメージは、複数のBTモジュールをサポートできます。

<!-- source:cn p4 unit:2 -->

### 1.1 カーネルの検討 {#11-kernel-considerations}

<!-- source:cn p4 unit:3 -->

1. wifi_chip_typeを最初に構成します。 システムは、chip_type に従って異なるlibbtライブラリを読み込む。

<!-- source:cn p4 unit:4 -->

```text
wireless-wlan {
compatible = "wlan-platdata";
wifi_chip_type ="ap6255"; //或者如”rtl8723ds”;
WIFI,host_wake_irq = <&gpio0 GPIO_D4 GPIO_ACTIVE_HIGH>;
status = "okay";
};
```

<!-- source:cn p4 unit:5 -->

2. BT DTSの設定

<!-- source:cn p4 unit:6 -->

```text
wireless-bluetooth {
compatible = "bluetooth-platdata";
clocks = <&rk808 1>;
clock-names = "ext_clock";
//wifi-bt-power-toggle;
uart_rts_gpios = <&gpio2 19 GPIO_ACTIVE_LOW>;
pinctrl-names = "default", "rts_gpio";
pinctrl-0 = <&uart0_rts>;
pinctrl-1 = <&uart0_gpios>;
//BT,power_gpio = <&gpio3 19 GPIO_ACTIVE_HIGH>;
BT,reset_gpio = <&gpio0 9 GPIO_ACTIVE_HIGH>;
BT,wake_gpio = <&gpio2 26 GPIO_ACTIVE_HIGH>;
BT,wake_host_irq = <&gpio0 4 GPIO_ACTIVE_HIGH>;
status = "okay";
};
&pinctrl {
wireless-bluetooth {
uart0_gpios: uart0-gpios {
rockchip,pins =
<2 19 RK_FUNC_GPIO &pcfg_pull_none>;
}
};
```

<!-- source:cn p5 unit:7 -->

前回BT DTS構成は、主にパワー制御、割込み、その他の機能ピンを定義します。 実際のハードウェア回路図に従って変更します。

<!-- source:cn p5 unit:8 -->

3. BTのパワー制御ドライバはnet/rfkill/rfkill-bt.cです。 /sys/class/rfkill/rfkill0/state を作成します。

<!-- source:cn p5 unit:9 -->

Bluetooth モジュールの手動で電源を出力する最初のコマンド。2番目の出力はオフになります。 Bluetooth が有効になっていると、自動的にシステムが出力されます。

<!-- source:cn p5 unit:10 -->

```text
echo 1 > /sys/class/rfkill/rfkill0/state
echo 0 > /sys/class/rfkill/rfkill0/state
```

<!-- source:cn p5 unit:11 -->

### 1.2 Androidの考慮事項 {#12-android-considerations}

<!-- source:cn p5 unit:12 -->

#### 1. . リップ {#1-libbt}

<!-- source:cn p5 unit:13 -->

ファームウェアをロードするなど、Bluetoothチップを初期化。 異なるチップは、一般的にチップベンダーによって供給される異なるリベット実装を使用します。 ソースは主に、ハードウェア/ブロードコム/libbtおよびハードウェア/realtek/rtkbt/code/libbt-vendorのコードと、それぞれBroadcomとRealtekを使用しています。 普段はBluetoothモジュールのポートやファームウェアのパスを超えて変更する必要はありません。 それぞれ、hardware/broadcom/libbt/conf/rockchip/rksdk/bt_vendor.confとhardware/realtek/rtkbt/code/vendor/etc/bluetooth/rtkbt.confの異なる設定ファイルを使用して、BroadcomとRealtekは異なる構成ファイルを使用します。

<!-- source:cn p6 unit:14 -->

#### 2. 青色 {#2-bluedroid}

<!-- source:cn p6 unit:15 -->

Bluedroid ソースは、システム/ビットの下にあります。 Android 9.0 以降では、コンパイルされたライブラリは libbluetooth.so です。 device/rockchip/rk3368/bluetooth/bdroid_buildcfg.h に構成可能なマクロをいくつか配置できます。

<!-- source:cn p6 unit:16 -->

デバイス上で /system/etc/bt_stack.conf を編集して、Bluedroid コンポーネントのログ出力レベルを変更します。

<!-- source:cn p6 unit:17 -->

snoop ロギングを制御するために "persist.bluetooth.btsnoopenable" を設定してください。 "persist.bluetooth.btsnooppath" は出力パスを変更し、デフォルトでは "/data/misc/bluetooth/logs/btsnoop_hci.log" になります。 "persist.bluetooth.btsnoopsize" は、snoop log ファイルのサイズを設定します。

<!-- source:cn p6 unit:18 -->

#### 3. . PCBA BTのテスト {#3-pcba-bt-testing}

<!-- source:cn p6 unit:19 -->

PCBA BT テスト コードは /dev/ttyS0 を Bluetooth モジュール ポートとして仮定します。 別のポートが必要な場合は、 /system/etc/bt_stack.conf で設定します。

<!-- source:cn p7 unit:20 -->

## 2 BTのトラブルシューティング {#2-bt-troubleshooting}

<!-- source:cn p7 unit:21 -->

### 2.1 BT が有効化できない {#21-bt-cannot-be-enabled}

<!-- source:cn p7 unit:22 -->

#### 1. . ハードウェアの問題 {#1-hardware-problems}

<!-- source:cn p7 unit:23 -->

(1)BTの電源投入タイミングが正しいかどうかを測定する。(2)32kクロックが正常に供給されているか確認する。(3)通常のシリアルポートデータの通信を検証する。

<!-- source:cn p7 unit:24 -->

#### 2. . ソフトウェアの問題 {#2-software-problems}

<!-- source:cn p7 unit:25 -->

(1) BT-module/host-CPU 通信ポートが正しく設定されていることを確認します。 (2) カーネル DTS がハードウェア設計にマッチすることを確認します。 (3) ファームウェアは Bluetooth モジュールと一致します。

<!-- source:cn p7 unit:26 -->

3. ソースは、Android 8.0 以降 Bluetooth スタックがデフォルトでBLE を必要とする状態です。 BLE-キャパブルモジュールは、Bluetoothが起動できないため、必要です。

<!-- source:cn p7 unit:27 -->

### 2.2 Bluetooth音楽のストッター {#22-bluetooth-music-stutters}

<!-- source:cn p7 unit:28 -->

#### 1. . ハードウェアの問題 {#1-hardware-problems-1}

<!-- source:cn p7 unit:29 -->

(1)BTのアンテナの正しいはんだ付けすることを確認して下さい; (2)BT RFの性能が条件を満たしているかどうか測定して下さい。

<!-- source:cn p7 unit:30 -->

#### 2. . ソフトウェアの問題 {#2-software-problems-1}

<!-- source:cn p7 unit:31 -->

ハードウェアによる音楽のストッタリングは、多くの場合、発生します。 Wi-Fi/BT 共存により、Wi-Fi ドライバーの稼働日が向上します。 多くの低端のWi-Fi / BTコンボモジュールは、Wi-FiまたはBTスキャン中にBluetooth音楽をストッタリングする可能性があります。

{% endraw %}
