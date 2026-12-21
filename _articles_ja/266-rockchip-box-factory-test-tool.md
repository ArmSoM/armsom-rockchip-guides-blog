---
title: Rockchipボックス工場テストツール:機能、老化およびシリアル番号の設定
description: Rockchipボックス工場テストツール:機能、老化およびシリアル番号の設定
excerpt: Rockchipボックス工場テストツール:機能、老化およびシリアル番号の設定
translation_key: 266-rockchip-box-factory-test-tool
slug: 266-rockchip-box-factory-test-tool
lang: ja
date: '2026-10-30'
author: ArmSoM 編集部 · Rockchip 資料に基づく
category: android
products: []
tags:
- ArmSoM
- Rockchip
- アンドロイド
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

この記事では、RK-YH-YF-501、工場テストツールの指示V3.0の技術的な体を保持します。 ソースは、Android 4.4以降とAndroid Qのサポートとの互換性を記録しますが、その計算機のエントリはV4.0を参照します。 不透明度が保持されます。 ArmSoM では、Rockchip Android SDK プラットフォームのリファレンスです。ボード、SoC、BSP、ツール、カーネルのバージョンを確認します。 LED、キーおよびフレームワークの動作はプロダクト適応を要求します;ArmSoMのハードウェア テストは行いません。 中国語PDFから3つの数字がすべて出ています。別々の英語数字は供給されていません。 [公式ArmSoMのドキュメント](https://docs.armsom.org/)を参照してください。

## 1 概要 {#1-overview}

工具は、生産装置と長期熟成の安定性を検査します。 USBドライブまたはSDカードは、PCBAのテストをトリガーするか、フルファームウェアを実行しているデバイスを完了します。 機能テストはWIFI、BT、LAN、SD、USB、HDMI、左右の音声、キー、LEDおよびCVBSをカバーします。 老化テストはCpu、Vpu、Gpuおよび記憶をカバーします。

## 2 機能テスト {#2-functional-tests}

### 2.1 インターフェイスプレビュー {#21-interface-preview}

![機能テストインターフェイス、中国のソースp。 6. ..](/assets/localized/figures/en/73324c48a2f225386c22.webp)

機能テストインターフェイス、中国のソースp。 6. ..

### 2.2 構成 {#22-configuration}

`Factory_Test.ini` を作成します。 アイテムの`activated`を`0`にセットして、それを無効化するか、`1`を有効にします。 `test_key` 再テストのショートカットをサポートするアイテムは、`test_key = 1` はリモートコントロールキー 1 のリテスト失敗したアイテムを押すことを意味します。 以下に示すパラメータとソースのコメントは、繰り返しコメントスラッシュを含む保存されます。

```ini
[WIFI]
activated = 1 //是否启用该测试项，1：开启， 0：禁用
wifi_ap = zhangwen //测试使用的 Wifi Ap 名称
password = //Wifi Ap 密码
connect = 1 //是否连接 wifi 测试，1：连接 AP, 0：不连接
db_start = -30 //信号强度范围
db_end = -70 //信号强度范围

[BT]
activated = 1 //是否启用该测试项，1：开启， 0：禁用
bt_name = //配置指定蓝牙名称，默认为空

[LAN]
activated = 1 ////是否启用该测试项，1：开启， 0：禁用
[SD]
activated = 1 ////是否启用该测试项，1：开启， 0：禁用
[USB]
activated = 1 ////是否启用该测试项，1：开启， 0：禁用
[HDMI]
activated = 1 ////是否启用该测试项，1：开启， 0：禁用
[CHNL]
activated = 1 ////是否启用该测试项，1：开启， 0：禁用
[LED]
activated = 1 ////是否启用该测试项，1：开启， 0：禁用
[REST]
activated = 1 ////是否启用该测试项，1：开启， 0：禁用
[CVBS]
activated = 1 ////是否启用该测试项，1：开启， 0：禁用
```

WIFI パラメータ: `wifi_ap` は AP 名で、`password` はパスワードであり、`connect = 1` は AP に接続します。`0` は接続しません。 `db_start` と `db_end` は、シグナル強度範囲を定義します。 BT `bt_name`は、Bluetoothデバイス名とデフォルトを空のものにします。 `CHNL`は左/右オーディオです。 `REST`は、RESETテストのソースのセクション名です。

### 2.3 設定を暗号化する {#23-encrypt-the-configuration}

`EncryptTool` ディレクトリーで `EncryptTool` を実行し、暗号化をクリックして `Factory_Test.ini` を選択します。 ツールは同じディレクトリに `Factory_Test_Signed.bin` を作成します。それを `Factory_Test.bin` に名前を変更します。

![暗号化ツール、中国ソースp。 8. .](/assets/localized/figures/en/013e1d85290c0491827e.webp)

暗号化ツール、中国ソースp。 8. .

### 2.4 機能テストの開始 {#24-start-functional-testing}

`Factory_Test.bin`をSDCardまたはUSBドライブのルートにコピーします。 デバイスに自動的に侵入すると、機能テストが始まります。

### 2.5 動作をテストする {#25-test-behavior}

| アイテム | 決定とノート |
|---|---|
| 無線LAN | 設定したAPを自動的に検索し、設定されたかどうかを接続し、結果を決定し、表示します。 エラーの理由は、備考に表示されます。 |
| ブルートゥース | Bluetoothデバイスを自動的に検索します。 デバイスが発見しなければならない名前を設定している場合。 それ以外の場合は、検出されたBluetoothデバイスパス。 インターフェイスは結果を表示します。 |
| ランチ | 結果の決定と表示を行うためのIPアドレスを自動的に取得します。 |
| SDカード | 自動的にファイル読み込み/書き込みを検証し、結果を表示します。 |
| USB | 複数のUSBポートが存在するときに、自動的にファイル読み取り/書き込みを検証します。リストの個々の結果に注目します。 |
| HDMI | 手動で自動再生されたビデオを検査します。 線または他の欠陥が渡るのなしで正常な再生。 デフォルトソース: `/sdcard/Aging_Test_Video.mp4`. |
| CVBS | 手動でCVBSに自動切換がHDMIスクリーンをオフにし、CVBSスクリーンに表示することを確認します。 |
| CHNL | 手動で聞く:右パスの左と女性の声に男性の声を聞いてください。 |
| LED | 手動で規則的なLEDの点滅を観察して下さい。 これは製品固有のものです。カーネルの LED 制御ノードを追加したり、`persist.sys.leds_path` で新しいノードパスを設定したりします。 |
| RESET | 基板の後部にリセットを保ちましょう。 パスは、ダイアログを却下し、成功を表示します。 製品固有のキーマッピングが必要です。 |

表示されるMacアドレスは、Ethernetアドレスにデフォルトで設定されます。

## 3 老化テスト {#3-aging-tests}

### 3.1インターフェイスプレビュー {#31-interface-preview}

![老化テストインターフェイス、中国の源p。 11.11.11](/docs/rockchip-box-factory-test-tool/images/cn-p011-1.webp)

老化テストインターフェイス、中国の源p。 11.11.11

### 3.2 設定 {#32-configuration}

`Aging_Test.ini` を作成します。 関数的なテストが最初に渡なければならないかどうかをインターロック制御します。 ボリューム生産のために、`system/usr/`または`/sdcard/`の下でファームウェアにビデオを埋め込むと、多くのUSBドライブやSDカードにコピーを避けることができます。

ボディは、V4.0 と後者は、Android 計算機で `000.=` を入力することで、老化画面を開くことができます。 V3.0カバーとは異なるので、実際のツールを確認してください。 既に存在するか、VPU の老化は始めることができません。 2つのデフォルトは`/sdcard/Aging_Test_Video.mp4`および`/sdcard/Aging_Test_Video_Float.mp4`です;`system/usr/`の下の源は優先順位を取ります。

```ini
[FactoryTest]
required = 0 ////是否必须要通过功能测试后，才能进行老化测试。
///// 1：必须通过功能测试， 0：不必通过功能测试
```

`required = 1`は機能テストパスを必要とします。 `0`は機能テストパスを必要としません。

### 3.3 設定を暗号化する {#33-encrypt-the-configuration}

機能テストの暗号化手順に従ってください。最終ファイルは`Aging_Test.bin`です。

### 3.4 老化を始めて下さい {#34-start-aging}

ルートSDカード/USBドライブに`Aging_Test.bin`を配置し、自動的に起動するようにインサートします。 スタート時に赤と緑のLEDが点滅します。 異常なプログラム終了後6秒は両方とも点灯します。テストエラーで両方のオフをオフにします。 これらのLEDの状態はプロダクト特定の構成を要求します。

### 3.5 出口の老化 {#35-exit-aging}

誤ったリモートコントロール出口を避けるために、ホームを押してデスクトップに戻ります。 一般的なものではなく、マッチングSDKフレームワークの変更が必要です。

## 4 シリアル番号のプロビジョニング {#4-serial-number-provisioning}

### 4.1 設定 {#41-configuration}

`SN_Test.ini` を作成します。 `adb_enable = 1` は ADB を有効化します。 `0` は無効にします。

```ini
[ADB]
adb_enable = 1 //开启或关闭 ADB 1：开启，0：关闭
```

### 4.2 設定を暗号化する {#42-encrypt-the-configuration}

機能テスト暗号化手順を使用して、`SN_Test.bin` を生成します。

### 4.3 暫定の有効化 {#43-enable-provisioning}

SDCard/USBドライブルートに`SN_Test.bin`を配置します。 外部シリアル番号の書き込みツールとして、自動的に ADB を有効にします。 別のツールは番号を書きます。この操作は ADB を有効化し、カスタマイズできます。

※3つの設定ファイルが1つのUSBドライブを共有する場合、機能テストはデフォルトでのみ起動します。**

{% endraw %}
