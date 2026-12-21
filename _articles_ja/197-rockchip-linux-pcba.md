---
title: RockchipLinux PCBAテスト開発者ガイド
description: RockchipLinux PCBAテスト開発者ガイド — V1.2.0
excerpt: RockchipLinux PCBAテスト開発者ガイド
translation_key: 197-rockchip-linux-pcba
slug: 197-rockchip-linux-pcba
lang: ja
date: '2026-10-26'
author: ArmSoM 編集部 · Rockchip 資料に基づく
category: system
products: []
tags:
- ArmSoM
- Rockchip
- Linux
- PCBA
- ビルドルート
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

# RockchipLinux PCBAテスト開発者ガイド

中国語/英語 RK-KF-YF-301 V1.2.0 (2025-12-13) のプロファイルに基づいて、中国は技術的なベースラインとして使用し、ApplicationNote English V1.1.2 を比較します(2021-07-30)。 技術的チャプター、プロトコル、パラメータ、コード、スクリーンショットはすべて保持され、レガシーフローは区別されます。 このArmSoMプラットフォームのリファレンスでは、実際のボード、SoC、SDK/BSP、周辺機器をチェックする必要があります。 テスト、フラッシュ、デバイスコマンドを実行できません。 回復の流れは、wipe_allを使用してユーザーデータをフォーマットします。それは単なる再起動ではありません。

ソース製品表: RK3328、RK3326、RK3358、PX30、RK3229、PX3-SE、RK3399、RK3288および他のLinuxプラットフォーム;ツールV1.7。

## 1. . PCBAテストツール {#1-pcba-test-tool}

### 1.1 概要 {#11-overview}

PCBAのテスト ツールは、生産の効率を改善するために、すぐに製品の機能を特定するのを助けるために、またはキーFCT(Functional Test)を呼び出します。 PCBAテストツールは、ウィンドウシステムの下で開発され、Windowsシステムで実行される唯一のサポートです。 デバイス側のテストプログラムでは、集中する必要がある機能やコンポーネントの完全性と品質を検証できます。 現在のテスト項目は下記のものを含んでいます:SDカード テスト、Wi-Fiテスト、Bluetoothテスト、DDRテスト、リングMICテスト、USBのホスト テスト、導かれたテスト、プレーバック テスト、録音テスト、ボタン テスト、PDM MICテスト、テストの可聴周波ライン、SPDIF IN/OUTテスト、等、将来拡張することができる。 これらのテスト項目はSDカード テスト、Wi-Fiテスト、Bluetoothテスト、DDRテスト、リング マイクロフォン テスト、USBのホスト テストが自動テスト項目である自動テスト項目および手動テスト項目、を含む;導かれた軽いテスト、プレーバック テスト、録音テスト、ボタン テスト、テストのPDM MICの可聴周波ラインは手動テスト項目です。 自動テスト項目は手動介入を必要としません。 試験を終了すると、合格または失敗した項目を含むテスト結果が直接報告されます。 マニュアルテスト項目は、テスト項目が渡されたか否かを手動で判断し、結果を与える必要があります(パスまたは失敗)。

### 1.2 テスト ツールの取付け {#12-test-tool-installation}

PCBAツールインストーラーPCBATool_Setup_xxxx.exeを実行します。, 正常に実行可能なプログラムと関連する構成ファイルや、指定されたディレクトリーでツールで使用される他のプログラムやライブラリファイルを生成するとき.

![RockchipLinux PCBAテスト開発者ガイド — en 6](/docs/rockchip-linux-pcba/assets/en-p006-figure-01.webp)

図1-1 PCBA ツールのインストールノート:カメラのテスト中に特定の瞬間にキャプチャされた単一フレーム画像を保存するために「CamData」ディレクトリが使用されます。 これらはBMP形式で保存されます。 現在は未使用です。 「言語」ディレクトリ: ツールの言語設定ファイルを保存します。 「ログ」ディレクトリ: ツールのテストプロセス中にさまざまなログファイルを保存して、後でトラブルシューティングを容易にします。 「Config.ini」: 設定情報、言語設定、その他の設定情報をツールの記録するツール構成ファイル。 注意:カスタムインストールディレクトリを指定すると、ADBツールの不具合が英語以外のパスで失敗するのを避けるために、パスの使用をフルイングリッシュ名で確認してください。

### 1.3 テスト ツールの紹介 {#13-test-tool-introduction}

図1-2はPCBAテスト ツールのメイン インターフェイスを示します

![RockchipLinux PCBAテスト開発者ガイド — en 7](/assets/localized/figures/en/833cd136afb75f0e1ecf.webp)

図1-2 PCBAツールインターフェース 上記図に示すように、PCBAツールは主に4つの部品を含有しました。 パート1はデバイス情報を表示します。 試験開始後、デバイス名とMACアドレスを取得します。 事前設定されたテスト設定は、テスト項目を選択することで読み込むことができます。 以下は、テスト項目の設定、テスト開始/停止、および手動でパス/失敗の結果を決定するための制御です。 パート2は、テスト項目の一覧ビューを表示し、テストカテゴリと結果を表示します。 パート3は、各テスト項目のプロセスの情報表示リストボックスで、テスト進捗と結果を表示します。 パート4はデバイス接続状況とテストパス結果を表示します。 ツールがデバイスが利用できる(ADBデバイスとして認識)検出された場合、緑色のボタンアイコンが表示されます。そうしないと、オレンジ色のボタンアイコンが表示されます。 完成時にこのエリアに試験結果が表示されます。

### 1.4 試験項目の構成 {#14-test-items-configuration}

主要なツールインターフェイスの「...」ボタンをクリックすると、テスト項目をロードしたり、F2ショートカットキーを押すと、設定項目の読み込みダイアログボックスが開きます。図1-3に示すように。 設定項目のJSONファイルを選択し、[開く]ボタンをクリックします。 選択した項目は、上記3部で説明したテスト項目リストボックスに表示され、各試験項目の定義されたテストタイプ(自動化または手動)に基づいて特定のテストタイプを表示します。 たとえば、JSON ファイルが図1-4に表示されている。

```text
{
    "meta": {
        "version": "1.0",
        "author": "rockchip_dep3",
```

```text
    "description": "PCBA Motherboard Functional Testing Configuration",
    "needreboot": true
},

"test_groups": [
    {
        "test_item": "ddr_test",
        "test_bin_name": "echo_ddr_test",
        "name": "DDR Test",
        "test_type": "auto",
        "description": "",
        "enable": 0,
        "is_loop_test":false,
        "is_first": false,
        "is_last": false,
        "is_check_sn": false
    },

    {
        "test_item": "emmc_test",
        "test_bin_name": "echo_emmc_test",
        "name": "EMMC Test",
        "description":"",
        "test_type": "auto",
        "enable": 0,
        "is_loop_test":false,
        "is_first": false,
        "is_last": false,
        "is_check_sn": false
    },

    {
        "test_item": "rtc_test",
        "test_bin_name": "echo_rtc_test",
        "name": "RTC Test",
        "description":"",
        "test_type": "auto",
        "enable": 0,
        "is_loop_test":false,
        "is_first": false,
        "is_last": false,
        "is_check_sn": false
    },

    {
        "test_item": "wifi_test",
        "test_bin_name": "echo_wlan_test",
        "name": "WIFI Test",
        "description":"",
        "test_type": "auto",
        "enable": 0,
        "is_loop_test":false,
        "is_first": false,
        "is_last": false,
        "is_check_sn": false
    },
```

```text
{
    "test_item": "bt_test",
    "test_bin_name": "echo_bt_test",
    "name": "BT Test",
    "description":"",
    "test_type": "auto",
    "enable": 0,
    "is_loop_test":false,
    "is_first": false,
    "is_last": false,
    "is_check_sn": false
},

{
    "test_item": "camera_test",
    "test_bin_name": "echo_camera_test",
    "name": "Camera Test",
    "description":"",
    "test_type": "auto",
    "enable": 0,
    "is_loop_test":false,
    "is_first": false,
    "is_last": false,
    "is_check_sn": false
},

{
    "test_item": "usbhost_test",
    "test_bin_name": "echo_usbhost_test",
    "name": "U-disk Test",
    "description":"",
    "test_type": "auto",
    "enable": 0,
    "is_loop_test":false,
    "is_first": false,
    "is_last": false,
    "is_check_sn": false
},

{
    "test_item": "sdcard_test",
    "test_bin_name": "echo_sdcard_test",
    "name": "SD-card Test",
    "description":"",
    "test_type": "auto",
    "enable": 0,
    "is_loop_test":false,
    "is_first": false,
    "is_last": false,
    "is_check_sn": false
},

{
    "test_item": "audio_play_test",
    "test_bin_name": "echo_audio_play_test",
```

```text
            "name": "Audio Playback Test",
            "description":"",
            "test_type": "manual",
            "enable": 0,
            "is_loop_test":false,
            "is_first": false,
            "is_last": false,
            "is_check_sn": false
        },

        {
            "test_item": "audio_record_test",
            "test_bin_name": "echo_audio_record_test",
            "name": "Recording Playback Test",
            "description":"",
            "test_type": "manual",
            "enable": 0,
            "is_loop_test":false,
            "is_first": false,
            "is_last": false,
            "is_check_sn": false
        },

        {
            "test_item": "key_test",
            "test_bin_name": "echo_key_test",
            "name": "Key Test",
            "description":"",
            "test_type": "manual",
            "enable": 1,
            "is_loop_test":false,
            "is_first": false,
            "is_last": false,
            "is_check_sn": false
        },
    },

    "mes_config": {
        "use_mes": false,
        "product":"RM1820SA0",
        "station":"FT1",
        "station_ip":"10.58.9.21",
        "note": "url_path1 use for actual production",
        "url_path1":
"http://rjiot.ruijie.com.cn/api/services/app/RuiJieATE/EquipmentUniversalPort",
        "note2": "url_path2 just use for test, don't use for production",
        "url_path2":
"http://10.60.5.223:8080/api/services/app/RuiJieATE/EquipmentUniversalPPort",
        "is_test": true,
        "ftp_server":"10.60.5.224",
        "ftp_port":"21",
        "username":"",
        "password":""

    }
}
```

以下は、JSON ファイルの例で、メタ: Basic 属性の 3 つのセクションに分けられます。 バージョンフィールドにはバージョン情報が含まれています。 著者は作者情報を含みます。 説明には、テストの詳細な説明が含まれています。 必要性再起動は、テストが完了した後に再起動が必要かどうかを示します。 test_group: アイテムの属性をテストします。 test_itemは、プログラム認識のテスト項目を識別します。 test_bin_nameは、テストボード上で実行できるプログラム名を指定します。PCツールアプリケーションと組み合わせてテストを実行します。名前はテスト項目名です。説明は、テスト項目の詳細な説明を提供します。 test_typeは、テスト項目タイプを示します。 現在マニュアルまたは自動 . 手動テスト項目は、テストツールのメインインターフェイスボタンを介して手動パス/失敗判定を必要とするマニュアルテスト項目を記述します, 自動は、テストツールが自動的にパス/失敗ステータスを決定し、表示する自動化されたテスト項目を記述します; is_loop_test , is_first , is_last , is_check_sn はカスタマイズ可能なテスト項目フィールドです. 不使用時は false に設定します。 mes_config: MESサーバーの設定。 試験結果をクラウドにアップロードするためのカスタマイズ可能なテスト項目フィールド。 利用しないでuse_mesを偽装する。 カスタム開発に必要なように変更します。 現在、サポートされているパブリック構成項目は次のとおりです。SDカードテスト、ボタンテスト、Wi-Fiテスト、Bluetoothテスト、オーディオ再生テスト、オーディオ録音テスト、USBホストテスト、RTCテスト、カメラテストなど。 今後のアップデートで公開テストを追加 RK3308プラットフォームでサポートされている構成項目には、SDカードテスト、Wi-Fiテスト、Bluetoothテスト、DDRテスト、マイクループバックテスト、USBホストテスト、LEDテスト、オーディオ再生テスト、音声録音テスト、ボタンテスト、PDMマイクテスト、オーディオラインインテスト、SPDIFイン/アウトテストなどが含まれます。 今後追加で延長された試験項目を追加することができます。 他のRockchipプラットフォーム上のチップは、要件とハードウェア開発ボードの可用性に基づいて、対応するテスト項目で構成できます。

![RockchipLinux PCBAテスト開発者ガイド — en 12](/assets/localized/figures/en/b4c005ea3cb6937f7f11.webp)

図1-3 PCBAテスト項目の構成ダイアログ

![RockchipLinux PCBAテスト開発者ガイド — en 13](/assets/localized/figures/en/92de8ba58e8d054e6d3d.webp)

図1-4 PCBA 構成が完了

#### 1.4.1 試験項目の紹介 {#141-test-items-introduction}

1. WiFiテスト:自動テスト項目。 WiFiテスト中、デバイスは、WiFiホットスポットをスキャンし、スキャン結果に基づいて成功を決定します。

2. Bluetoothテスト:自動テスト項目。 古いプラットフォームでは、Bluetoothテストは、デバイスが最初にBluetoothデバイスを自動的に無効化し、Bluetoothを再エナブルし、ファームウェアをロードした後にそれをアクティブにします。 新規プラットフォームでは、この無効化と再エナブルなステップが省略されます(ファームウェアは起動時に自動的に読み込みます)。 その後、Bluetooth コントロール インターフェイス hci0 が正常に機能し、Bluetooth ハードウェア アドレスが現在あるかどうかによって成功が決定されます。

3. DDRテスト:自動テスト項目。 DDRをテストすると、デバイスのDDR容量が自動的に読み込まれます。 読みが正しいかどうかを判断します。

4. EMMCテスト:自動テスト項目。 EMMCをテストするとき、デバイスがEMMC容量を自動的に読み込む。 読みが正しいかを判断します。

5. RTCテスト:自動テスト項目。 RTC をテストするときは、システム時間が固定値に設定されます。 一定期間の眠りにプロセスを入れます。 ウェイクアップ時に、時刻が読み込まれて、時刻が固定値と一致するかどうかを確認します。 一貫性のある場合、テストは成功します。そうしないと失敗します。

6. SDカードテスト:自動テスト項目。 SDカードのテスト時にテストスクリプトが実行されます。 SDカードが差し込まれ、デバイスノードが存在するかどうかのテストチェックを行います。 現時点では、SDカードが指定されたファイルディレクトリに自動的にマウントされ、その容量が記録されます。 デバイスノードが60秒以内に検出されない場合、エラーが報告され、テスト終了が自動的に行われます。

7. USB ホスト テスト: 自動テスト項目。 USBホスト機能をテストするときは、テストスクリプトが実行されます。 USBホストデバイスをインサートし、テストデバイスノードが存在するかどうかを確認します。 現時点では、ホストデバイスが指定されたファイルディレクトリに自動的にマウントされ、デバイス容量が記録されます。 デバイスノードが60秒以内に検出されない場合、エラーは自動的に報告され、テスト終了します。

8. CAMERAテスト:自動テスト項目。 CAMERAテスト中、v4l2_capture.shテストスクリプトは、JPG形式で保存を優先する、写真キャプチャ用の利用可能なカメラデバイスを取得するために使用されます。 保存した写真のフォーマットの正しい精度を検証するために、photo_check.shを使用することで成功が決定されます。

9. LEDテスト: 手動テスト項目。 LEDテスト中、装置は第1ラウンド、第2ラウンドの緑色ライト、第3ラウンドの青色ライト、および4ラウンドで白色光(すべての3色を組み合わせる)を表示します。 各光が正しく照らすかどうかに基づいてテストの成功か失敗を定めるために手動介入は要求されます。 パスまたは失敗ボタンをクリックすると、次のテスト項目に進みます。

10. 可聴周波プレーバック テスト: 手動テスト項目。 オーディオ再生テスト中に、デバイスは指定された場所に保存されたオーディオデータを再生します。 手動で、オーディオ品質に基づいてテストの成功または失敗を決定します。 パスまたは失敗ボタンをクリックすると、次のテストに進みます。

11. 録音テスト:手動テスト項目。 録画機能をテストする際に、デバイスは、現在のマイクによってキャプチャされたオーディオのセグメントを継続的に記録し、デバイスを介して録音されたサウンドを再生します。 テスターは、再生された音質に基づいてテストの成功または失敗を決定しなければなりません。 パスまたは失敗ボタンをクリックすると、次のテストに進みます。

12. 主テスト:手動テスト項目。 鍵をテストするときは、テスターはキーを物理的に押しなければなりません。 デバイスがキープレスを検出すると、ツールは特定のキーが押されたことを示します。 すべてのボードレベルの定義された実行可能なキーが押された場合、ツールはポップアップ通知を表示します。 この通知を渡すことでテストの成功を示します。そうしないと、テストは失敗します。 試験結果は手動判断を必要とします。 パスまたは失敗ボタンをクリックすると、次のテスト項目に進みます。

13. PDM の Mic テスト: PDM の Mic の機能を確認する手動テスト項目。 演者が、再生されたオーディオに基づいてテストの成功または失敗を判断する必要があります。 パスまたは失敗ボタンをクリックすると、次のテストに進みます。

14. 試験の可聴周波ライン:手動テスト項目。 ボードレベルでオーディオラインインデバイスを投入した後、音楽が再生されます。 スピーカーの音出力に基づいて、テスターはテストの成功や失敗を判断しなければなりません。 パスまたは失敗ボタンをクリックすると、次のテスト項目に進みます。

15. SPDIF の入出力テスト: 手動テスト項目。

#### 1.4.2 試験プロセスの紹介 {#142-test-process-introduction}

ステップ1:PCBAテストツールを正しくインストールした後、ツールを起動します。 右下隅に緑色のボタンアイコンが表示された場合、ツールはPCに接続されたADBデバイスを正常にスキャンしたことを示します。 デバイス接続が失敗すると、オレンジ色のボタンアイコンが右下隅に現れ、デバイスが現在使用できないことを示します。 Step2:メインインターフェイスの[...]ボタンをクリックするか、F2ショートカットキーを押します。 設定項目の読み込みダイアログを開きます。 設定項目の必要なJSONファイルを選択し、[開く]ボタンをクリックします。 メインツールウィンドウのテストリストボックスは、今後のテスト項目が表示されます。

ステップ3: [テストを開始]ボタンをクリックすると、すべての自動テスト項目と最初の手動テスト項目が同時にテストされます。 自動テスト項目は[Pass]をクリックするか、[Fail]を入力する必要はありません。 下記の図1-5に示すように。

![RockchipLinux PCBAテスト開発者ガイド — en 15](/assets/localized/figures/en/6739bd2010eee9603665.webp)

図1-5 PCBA 開始試験 Step4: 手動テスト項目は単一項目のテストです。 各テストが完了したら、[pass] または [not pass] をクリックして、現在のテスト項目を終了し、次のテスト項目を入力します。 ボタンテストを除き、詳細ボタン名が情報プロンプトウィンドウ(デバイスプログラムによって指定される必要があります)に表示されます。 試験完了後、窓が急増し、他の試験項目は手動でパスするか否かを判断する必要があります。

![RockchipLinux PCBAテスト開発者ガイド — ja 16](/assets/localized/figures/en/d24dcc2ed71f1b310eba.webp)

図1-6 PCBAボタンテスト

#### 1.4.3 カメラテスト項目(レガシー英語セクション;中国V1.2.0から削除) {#143-camera-test-item-legacy-english-section-removed-from-chinese-v120}

カメラテストは特別なアイテムなので、こちらで紹介します。 プラットフォームの差異により、プラットフォームによってはカメラのテストが異なるようにサポートされます。 PCBAテストツールは、プラットフォームの状況に応じてこの項目を既に判断しています。 現在のプラットフォームがカメラテスト項目をサポートしていない場合、ツールインターフェイスの右側にある「カメラテスト」ボタンはグレー化され無効になります。 このセクションは省略できます。サポートされている場合、ボタンは通常表示されます。

![RockchipLinux PCBAテスト開発者ガイド — ja 16](/docs/rockchip-linux-pcba/assets/en-p016-figure-02.webp)

Config.iniファイル内のDev_Plateform変数はプラットフォーム定義を提供します。 変数が割り当てられていない場合、「カメラテスト」ボタンは普通に表示されますが、ボタンを押しているとサポートされていないプラットフォームによるエラーが発生し、機能が利用できなくなります。 関連するビンプログラムをカメラテストで使用している:V4l2_test:カメラストリームからデータをキャプチャし、ファイルに書き込むために使用されます。 関連するソースコードは ./external/rk_pcba_test/camera_api ディレクトリにあります。 nv12_to_bmp_main:それはPCのPCBA用具の表示のためのbmpフォーマットにV4l2_testのビン プログラムによって貯えられるnv12のデータ フォーマット ファイルを変換するのに使用されています。 libyuv.a 静的ライブラリと共同作業する必要があります。 関連するソースコードは ./external/libyuv にあります。

#### 1.4.4 アイテムの再起動 {#144-reboot-items}

設定ファイルには、rebootオプションがrebootが要求されるかどうかを制御するメタタイプの設定が含まれています。

```text
"meta": {
    "version": "1.0",
    "author": "rockchip_dep3",
    "description": "PCBA Motherboard Functional Testing Configuration",
    "needreboot": true
},
```

A/B システムのような二重rootfsシステム、system_aはデフォルトで正常なシステムimgファームウェアを更新するのに使用されていますpcba_rootfs.imgを更新するのに、system_b使用されます。 このオプションが選択されると、すべての設定されたテスト項目が渡された場合、通常のシステムに再起動します。 対照的に、他の単一システム プラットフォームは、再起動後にPCBAテスト用のrootfsファイル システムに入ります。

### 1.5 さらなる開発ガイド {#15-further-development-guide}

PCBAテストツールがさらなる開発を行う必要がある場合、テストアイテムを拡大するためには簡単です。次の手順に従ってPCBAテストツールに独自のテスト項目を追加するだけです。

#### 1.5.1 開発プロセスの紹介 {#151-development-process-introduction}

ソフトウェア開発環境VS2022をインストールします(デフォルトC++デスクトップ開発オプションを選択し、V143ビルドツールのC++ MFCツールがチェックされていることを確認してください)。図1-8に示すように。

![RockchipLinux PCBAテスト開発者ガイド — en 17](/docs/rockchip-linux-pcba/assets/en-p017-figure-01.webp)

図1-8 PCBAデスクトップアプリケーションツール開発環境 ソースコードプロジェクトを開き、リソースビューのIDD_SETTING_DIALOGダイアログに新しいテスト項目を追加し、チェックボックス制御を追加し、IDとキャプションの名前を変更します。

文字列変数のテスト項目を追加し、Bolean 変数を SettingBase.h ヘッダーファイルへ選択するかどうかを指定します。 CIniSettingBase クラスで定義される:

![RockchipLinux PCBAテスト開発者ガイド — ja 18](/docs/rockchip-linux-pcba/assets/en-p018-figure-01.webp)

![RockchipLinux PCBAテスト開発者ガイド — ja 18](/docs/rockchip-linux-pcba/assets/en-p018-figure-02.webp)

図1-8 定義するテスト項目文字列変数を追加し、Boolean Variable を選択するかどうか。これらの2つの変数の初期化の割り当ては、SettingBase.cppソースコードファイルにあるLoadToolSettingインターフェイスに追加されます。 別のテスト項目変数の割り当てを参照してください。

![RockchipLinux PCBAテスト開発者ガイド — ja 18](/docs/rockchip-linux-pcba/assets/en-p018-figure-03.webp)

![RockchipLinux PCBAテスト開発者ガイド — ja 18](/docs/rockchip-linux-pcba/assets/en-p018-figure-04.webp)

図1-9 変数の初期化 試験項目名と、Config.iniファイルでデフォルトで設定されているかを指定します。 図1-8に示すようにSDカードテスト項目を例に取ります。 SdcardName は、SD カードのテスト項目の変数名で、echo_sdcard_test は、ボード上で実行するビンプログラムの名前です。 SdcardTest 変数はデフォルト選択状態を表し、0 はデフォルトでは選択されていない、そして 1 はデフォルトで選択される。 これらの2つの変数の値は、コード内で解析されます。

![RockchipLinux PCBAテスト開発者ガイド — ja 18](/docs/rockchip-linux-pcba/assets/en-p018-figure-05.webp)

図 1-10 PCBA config.ini 変数 対応するテスト項目の中国語と英語の文字が、ソフトウェアインターフェイスに表示するために、言語設定ファイル Chinese.ini / English.ini に追加されます。 また、SDカードテスト項目を例に取ります。新たに追加されたテスト項目のID番号に従って、中国語表示を試験項目に追加します。 [DIALOG_129]:129は、IDD_SETTING_DIALOGダイアログリソースIDを示しています。 BUTTON_1010: 1010はSDカード テスト項目のリソースID、等しい印の後の内容はソフトウェア インターフェイスで「SDカード」の名前を表示しようとしています。 注意:

リソース ID は VS プロジェクトで確認できます。resource.h を開き、特定のダイアログ ボックスの ID 番号またはチェック ボックスを取得します。 echo_sdcard_testは、config.ini の SdcardName 変数の値と一致しています。 等しい記号の後の内容はソフトウェア インターフェイスのテスト項目のリスト箱で示されるひもです。

![RockchipLinux PCBAテスト開発者ガイド — en 19](/docs/rockchip-linux-pcba/assets/en-p019-figure-01.webp)

![RockchipLinux PCBAテスト開発者ガイド — en 19](/docs/rockchip-linux-pcba/assets/en-p019-figure-02.webp)

図1-11 PCBA Chinese.ini 変数 PcbaTest.cpp ソースファイルと PcbaTest.h : 新しいテスト項目のテストインターフェイスを追加します。

![RockchipLinux PCBAテスト開発者ガイド — en 19](/docs/rockchip-linux-pcba/assets/en-p019-figure-03.webp)

![RockchipLinux PCBAテスト開発者ガイド — en 19](/docs/rockchip-linux-pcba/assets/en-p019-figure-04.webp)

図1-12 新しいテスト項目のIPSearchDlg.cppソースコードファイル用のテストインターフェイスを追加します。 initTestCaseインターフェイスは、新しいテスト項目を選択するためのコードを追加します。他のテスト項目コードを参照してください。 たとえば:

```text
if (m_Configs.bCpuTest) {
TestCase.TestName = m_Configs.strCpuTest;
TestCase.bAuto = true;
TestCase.bTestLoop = true;
TestCase.nTestStatus = TEST_UNDO;
m_TestCaseList.push_back(TestCase);
}
```

DoTestItem インターフェイスは、新しいテスト項目コードを選択し、実行するためのコードを追加します。他のテスト項目コードを参照してください。 たとえば:

```text
else if (strTestName.compare(m_Configs.strCpuTest) == 0)
{
 ret = m_DevTest.CpuTest(m_TestSocket, wstr2str(strTestName));
}
```

Note: TestCase 構造は、以下に示すように定義されます。

![RockchipLinux PCBAテスト開発者ガイド — en 20](/docs/rockchip-linux-pcba/assets/en-p020-figure-01.webp)

図1-13 ConfigDlg.cppのソースコードにおけるテスト項目構造の詳細な定義: BOOL CConfigDlgでテスト項目チェックボックスを取得する選択したステータスを追加します。:OnInitDialog() . たとえば:

```text
((CButton*)GetDlgItem(IDC_CHECK_CPU))->SetCheck(m_Configs.bCpuTest  ?BST_CHECKED:
BST_UNCHECKED);
```

Void CConfigDlg::OnBnClickedBtnOk() のデフォルト選択状態のセットアップコードを追加します。 たとえば:

```text
m_Configs.bCpuTest       = (((CButton*)GetDlgItem(IDC_CHECK_CPU))->GetCheck() ==
BST_CHECKED);
```

今回の時点で、エラーなしでコンパイルした後に新しいテスト項目が終了します。 ツールを実行し、デバッグをブレークポイントし、DEBUGモードでトレースして、新しいテスト項目コードが正常に実行されているかどうかをすばやく見つけます。

#### 1.5.2 パッケージおよび解放用具 {#152-package-and-release-the-tool}

Inno Setup Inno Setupをインストールすることは、小型でシンプルなウィンドウの下に無料の実行ソフトウェアです。 ソフトウェアダウンロードアドレス: セットアップされていないダウンロードアドレス. PCBATool_package

PCBATool_packageはパッケージツールが保存されるディレクトリです。 コンパイル、サポートされている言語設定ファイル、およびツールが使用するツール動的ライブラリdllがこのディレクトリに保存されると、PCBA実行可能プログラムとini構成ファイルがリリースされます。 Inno Setupの構成ファイルであるpcbatool_setup.issを開きます。 必要なAPP情報を変更した後、実行する「実行」 (F9ショートカットキー) を実行します。 正しく実行した後、PCBATool_packageディレクトリの同じレベルの出力ディレクトリにパッケージ化されたインストールファイルを生成します。 インストール不要で、キャンセルボタンを押したまま、インストールプロセスを同時に実行します。必要に応じて、インストールプロセスを実行します。

![RockchipLinux PCBAテスト開発者ガイド — en 21](/assets/localized/figures/en/05c951919c1442106444.webp)

図1-14 PCBATool_packageディレクトリのリスト

![RockchipLinux PCBAテスト開発者ガイド — en 21](/docs/rockchip-linux-pcba/assets/en-p021-figure-02.webp)

図1-15 情報設定コンパイルの詳細は、パック可能なツールを編集します

### 1.6 ソースコード取得 {#16-source-code-obtaining}

PCBAテストツールをさらに発展させる必要がある場合は、ソースコードはFAEから入手できます。 ソースコードアドレス:

```text
git clone ssh://10.10.10.29:29418/linux/rk_pcba_tool
```

## 2. . PCBAソフトウェア設計ガイド {#2-pcba-software-design-guide}

### 2.1 設計ブロック図 {#21-design-block-diagram}

![RockchipLinux PCBAテスト開発者ガイド — en 22](/docs/rockchip-linux-pcba/assets/en-p022-figure-01.webp)

図2-1 PCBAデザインブロック図の変数

1. 試験ツールは、ADBプロトコルを介してデバイスと通信します。

2. 各試験プログラムは独立したプロセスであり、それぞれに影響を与えません。

### 2.2 デザインプロセス {#22-design-process}

![RockchipLinux PCBAテスト開発者ガイド — en 23](/docs/rockchip-linux-pcba/assets/en-p023-figure-01.webp)

図2-2 PCBAテストフロー図の変数

### 2.3 PCBAコマンドとプロトコルフォーマット {#23-pcba-command-and-protocol-format}

ADB上のソケットを介してPCとデバイスが通信します。 コマンド:

```text
Command:<TYPE><TEST_ITEM><CMD><MSG>
Response:<TYPE><TEST_ITEM><RES><MSG><STATUS><RESULT><ERR_CODE>
```

### 2-1 コマンド {#2-1-command}

| フィールド/値 | 意味 |
| --- | --- |
| `TYPE` | タイプ(ソースヘッダ spells TPYE) |
| `TEST_ITEM` | 試験名 |
| `CMD` | 実行コマンド |
| `MSG` | 追加データ |

### 2-2 応答 {#2-2-response}

| フィールド/値 | 意味 |
| --- | --- |
| `TYPE` | タイプ(ソースヘッダ spells TPYE) |
| `TEST_ITEM` | 試験名 |
| `RES` | 応答コマンド |
| `MSG` | 追加データ |
| `STATUS` | ステータス |
| `RESULT` | 試験結果 |
| `ERR_CODE` | エラーコード |

### 2-3タイプ {#2-3-type}

| フィールド/値 | 意味 |
| --- | --- |
| `CMD` | PC はデバイスにコマンドを送信 |
| `RES` | デバイスはPCに応答 |

### 2-4 TEST_ITEM {#2-4-test_item}

| フィールド/値 | 意味 |
| --- | --- |
| `KEY_test` | 特定のテスト; 名前は実行可能に一致しなければなりません; 拡張可能 |
| `SDCard_test` | 特定のテスト; 名前は実行可能に一致しなければなりません; 拡張可能 |
| `AUDIO_test` | 特定のテスト; 名前は実行可能に一致しなければなりません; 拡張可能 |
| `HDMI_test` | 特定のテスト; 名前は実行可能に一致しなければなりません; 拡張可能 |
| `CAMERA_test` | 特定のテスト; 名前は実行可能に一致しなければなりません; 拡張可能 |
| `USB_HOST_test` | 特定のテスト; 名前は実行可能に一致しなければなりません; 拡張可能 |
| `LED_test` | 特定のテスト; 名前は実行可能に一致しなければなりません; 拡張可能 |
| `...` | 特定のテスト; 名前は実行可能に一致しなければなりません; 拡張可能 |

### 2-5 CMD/RES {#2-5-cmdres}

| フィールド/値 | 意味 |
| --- | --- |
| `ENTER` | テスト項目なしでテスト モードを、入れて下さい |
| `EXIT` | 試験項目なしでテスト モードを、出て下さい |
| `START` | 試験開始 |
| `SAVE` | 試験結果の保存 |
| `QUERY` | クエリテストステータス |

### 2-6 MSGの特長 {#2-6-msg}

| フィールド/値 | 意味 |
| --- | --- |
| `msg` | コマンドで送信されたデータや応答で返されるデータ。 省略すると、 |

### 2-7 スタタス {#2-7-status}

| フィールド/値 | 意味 |
| --- | --- |
| `ACK` | 応答が成功し、デバイスはすべてのPCコマンドに応答しなければなりません |
| `NAK` | 失敗した応答 |

### 2-8 再処理 {#2-8-result}

| フィールド/値 | 意味 |
| --- | --- |
| `TESTING` | 試験・試験 |
| `PASS` | 渡された |
| `FAIL` | 失敗しました |
| `VERIFY` | 完了テスト;結果の確認 |
| `PRESS` | ボタン テストだけ: 押されるキー |

### 2-9 ERR_CODE {#2-9-err_code}

| フィールド/値 | 意味 |
| --- | --- |
| `err_code` | 失敗の理由; 0x01–0xFF; 終了時に省略 |

1. pcbaテストモードを入力してください テストモード:{"TYPE":"CMD", "CMD":"ENTER"} チェックモードの応答を入力します。: 正しい: {"TYPE":"RES"、 "RES":"ENTER"、 "STATUS":"ACK"} 間違った: {"TYPE":"RES"、 "RES":"ENTER"、 "STATUS":"NAK"、 "ERR_CODE":"err_code"}

2. pcbaテストモード出口のpcbaテスト モード:{"TYPE":"CMD"、CMD":"EXIT"}出口のテスト モード:{"TYPE":"RES"、CMD":"EXIT"、STATUS":"ACK"}

スタッフ:「TUS」、 ERR_CODE":"err_code"}

3. ボタンテスト項目を例に挙げます。他のテスト項目は、同様のテストを開始します {"TYPE":"CMD", " TEST_ITEM ":"KEY-TEST, "CMD":"START"} 試験モード応答を入力します。 {"TYPE":"RES", " TEST_ITEM 以下は、 弊社が担当する「 」と「 」の「 」を、 以下に「 」と「 「 」という。 TEST_ITEM 所在地:東京都港区、代表取締役社長:小田 宏 ERR_CODE":"err_code"}

4. クエリテストステータス {"TYPE":"CMD", " TEST_ITEM":"test_item 問い合わせのステータスに対する応答: エラー応答: {"TYPE":"RES", " TEST_ITEM":"test_item , , , . , , ', ', , '", ', ", ",", ", ","," ERR_CODE":"err_code "} 試験:{"TYPE":"RES", " TEST_ITEM":"test_item 弊社では、弊社、弊社、弊社、製品、サービス、サービス、サービス、およびサービス、サービス、サービス提供、サービス、サービス、サービスのご提供をしております。 TEST_ITEM":"test_item 結果は、"RES":"QUERY"、"MSG":"msg"、"STATUS":"ACK"、"RESULT":"PASS"} です。 結果は、 "TYPE":""、" TEST_ITEM":"test_item , "RES":"QUERY", "MSG":"msg", "STATUS":"ACK", "RESULT":"VERIFY"} 試験失敗:{"TYPE":"RES", " TEST_ITEM":"test_item , , , . , , ', ', , '", ', ", ",", ",",",", ", ",", " ERR_CODE":"err_code "} ボタンを押します: {"TYPE":"RES", " TEST_ITEM":"key_test 「、"RES":"QUERY"、"MSG":"msg"、"STATUS":"ACK"、"RESULT":"PRESS"}"」は、ボタンテストのみで対応しています。

## 3. . PCBAのテストのためのコードフレームワーク {#3-code-framework-for-pcba-testing}

### 3.1 コードフレームワーク {#31-code-framework}

PCBAのテストコードは、デバイス上で実行されるテスト項目のバイナリプログラムで、別々に実行できます。 実験プログラムは、プロジェクトソースディレクトリ/extenal/rk-pcba-テストにあり、構造は次の通りです。

```text
├── audio_test.h
├── bt_test.h
├── cJSON
│   ├── cJSON.c
│   └── cJSON.h
├── CMakeLists.txt
├── common.c
├── common.h
├── cpu_test.h
```

```text
├── ddr_test.h
├── echo_audio_linein_test.c
├── echo_audio_play_test.c
├── echo_audio_record_test.c
├── echo_audio_test.c
├── echo_auto_test.c
├── echo_bt_test.c
├── echo_camera_test.c
├── echo_cpu_test.c
├── echo_ddr_test.c
├── echo_discovery.c
├── echo_emmc_test.c
├── echo_ir_test.c
├── echo_key_test.c
├── echo_led_test.c
├── echo_pcbatest_server.c
├── echo_ringmic_pdm_test.c
├── echo_ringmic_test.c
├── echo_rotary_test.c
├── echo_rtc_test.c
├── echo_sdcard_test.c
├── echo_touchpad_test.c
├── echo_usbhost_test.c
├── echo_wlan_test.c
├── emmc_test.h
├── key_test.h
├── led_test.h
├── LICENSE
├── mic_test_Linux
│   ├── Makefile
│   ├── record_test.c
│   ├── record_test.h
│   ├── vibrate_test.c
│   └── vibrate_test.h
├── pcba_minui
│   ├── audio_play_test.c
│   ├── audio_play_test.h
│   ├── audio_record_test.c
│   ├── audio_record_test.h
│   ├── bt_test.c
│   ├── bt_test.h
│   ├── common.h
│   ├── ddr_test.c
│   ├── ddr_test.h
│   ├── debug.h
│   ├── emmc_test.c
│   ├── emmc_test.h
│   ├── key_test.c
│   ├── key_test.h
│   ├── Language
│   │   ├── language_cn.h
│   │   ├── language_en.h
│   │   └── language.h
│   ├── list.h
│   ├── minui
│   │   ├── Android.mk
```

```text
│   │   ├── events.c
│   │   ├── font_10x18.h
│   │   ├── graphics_adf.c
│   │   ├── graphics.c
│   │   ├── graphics_drm.c
│   │   ├── graphics_fbdev.c
│   │   ├── graphics.h
│   │   ├── minui.h
│   │   ├── mkfont.c
│   │   └── resources.c
│   ├── minzip
│   │   ├── Android.mk
│   │   ├── Bits.h
│   │   ├── DirUtil.c
│   │   ├── DirUtil.h
│   │   ├── Hash.c
│   │   ├── Hash.h
│   │   ├── inline_magic.h
│   │   ├── Inlines.c
│   │   ├── Log.h
│   │   ├── SysUtil.c
│   │   ├── SysUtil.h
│   │   ├── Zip.c
│   │   └── Zip.h
│   ├── mtdutils
│   │   ├── Android.mk
│   │   ├── flash_image.c
│   │   ├── mounts.c
│   │   ├── mounts.h
│   │   ├── mtdutils.c
│   │   ├── mtdutils.h
│   │   ├── rk29.c
│   │   └── rk29.h
│   ├── pcba_core.c
│   ├── recovery_ui.h
│   ├── res
│   │   └── udisktester.sh
│   ├── rtc_test.c
│   ├── rtc_test.h
│   ├── safe_iop.c
│   ├── safe_iop.h
│   ├── screen_test.c
│   ├── screen_test.h
│   ├── screen_ui.h
│   ├── script.c
│   ├── script.h
│   ├── script_parser.c
│   ├── script_parser.h
│   ├── sdcard_test.c
│   ├── sdcard_test.h
│   ├── strlcat.c
│   ├── strlcpy.c
│   ├── test_case.h
│   ├── touch_test.c
│   ├── udisk_test.c
│   ├── udisk_test.h
```

```text
│   ├── ui.c
│   ├── wlan_test.c
│   └── wlan_test.h
├── pcbatest_server.h
├── rk_pcba_test
│   ├── audio_test_start.wav
│   ├── font.png
│   ├── fw_bcm4339a0_ag.bin
│   ├── photo_check.sh
│   ├── rectest_400hz.wav
│   ├── sdcard_test.sh
│   ├── switch_inoutput.sh
│   ├── test_config.cfg
│   ├── usbhost_test.sh
│   ├── v4l2_capture.sh
│   ├── vibration.wav
│   └── wifi.sh
├── rk_pcba_test_led.h
├── rtc_test.h
├── tinyalsa
│   ├── asoundlib.h
│   ├── pcm.c
│   ├── tinycap.c
│   └── tinyplay.c
└── wlan_test.h
```

### 3.2 コードフレームワークの紹介 {#32-code-framework-introduction}

デバイスがPCBAテストに含まれている場合、デバイスはTCPのサーバーとして使用され、PCはクライアントとして使用されます。デバイスとPC間の相互作用は、主にecho_pcbatest_server.cコードで示されています。 echo_pcbatest_server.cのデバイスとPCの相互作用プロセスは、次の図に示されます。

![RockchipLinux PCBAテスト開発者ガイド — en 30](/docs/rockchip-linux-pcba/assets/en-p030-figure-01.webp)

図3-1 PCBAデバイス側のテストコードフレームワーク

### 3.3 ファームウェアの生成 {#33-firmware-generation}

現時点では、PCBAテストプログラムを2つの方法でコンパイルすることができます。 PCBAテスト構成で別途rootfsファームウェアを生成し、rootfsパーティションに別々にダウンロードすることです。 システムの始動後、PCBAテスト環境に直接入力します。 今回は、接続がPCに接続し、PCBAテストツールを試すために使用できます。 別の方法は、PCBAテストプログラムを回復モードに統合して、PCBAテストプログラムを開始するために、誤って特別なPCBAテストコマンドを書き込むことです。 試験終了後、誤差でPCBAテストコマンドがクリアされ、再起動後にシステムが正常なシステムに入ります。 両方向に長所と短所があります。 メモリーが限られている場合は、最初の1つを選ぶことができます。 欠点は、rootfsパーティションを2回ダウンロードし、PCBAテストのファームウェアを一度にダウンロードし、完了後に通常のシステムファームウェアをダウンロードする必要があることです。 メモリが十分であるとき、第2の方法を選ぶことができますテストはあります

試験完了後、通常システムを入力するように自動的に再起動し、ファームウェアを再度ダウンロードする必要はありません。

#### 3.3.1 rootfs ファームウェアを別々に生成 {#331-generate-rootfs-firmware-separately}

1. PCBA 構成ファイル (Buildroot) ビルドルート/コンフィグ/ディレクトリ内の, 対象プラットフォームの対応する PCBA 設定ファイル rockchip_rkxxxx_pcba.defconfig (xxxx は特定の RK チッププラットフォームモデルを記述する) が見つからない場合, ベーステンプレートとして、buildroot/configs/ ディレクトリから任意の機能 rootfs システム defconfig ファイルを使用して、新しい PCBA 構成ファイルを作成することができます。 この新しいファイルへのテストに必要なすべてのPCBA機能モジュールと必要な構成パラメータを統合します。 重要な構成 rockchip_rkxxxx_pcba.defconfig ファイルは、次のコア構成を含める必要があります。

```text
#include "base/pcba.config"
```

構成の推薦:実際のテスト条件に基づいて、defconfigに対応する機能モジュール構成を加えて下さい。 たとえば、RK3328プラットフォームを試すことで、次のテスト項目のサポートが必要である場合:Wi-Fi機能テスト、Bluetooth機能テスト、カメラ機能テスト、オーディオ再生テスト、オーディオ録音テスト、USBドライブテストでは、以下の設定項目または構成ファイルを構成ファイルに追加します。

```text
#include "fs/vfat.config"
#include "multimedia/audio.config"
#include "multimedia/camera.config"
#include "multimedia/gst/audio.config"
#include "multimedia/gst/camera.config"
#include "multimedia/gst/rtsp.config"
#include "multimedia/gst/video.config"
#include "multimedia/mpp.config"
#include "wifibt/bt.config"
#include "wifibt/wireless.config"
```

![RockchipLinux PCBAテスト開発者ガイド — en 32](/docs/rockchip-linux-pcba/assets/en-p032-figure-01.webp)

図3-2 ルートファイルシステムにおけるPCBAの特定構成

2. ビルドルートが環境を確かめることを確認してください。 ビルドルート/パッケージ/ロックチップ/ロックチップ/pcba/ディレクトリの存在を確認します。 これにより、コンフィグとrockchip-pcba.mk設定ファイルが完全にビルド環境を確実に保持します。

3. ビルドルートのpcba コンパイル 設定ファイルの準備後、SDK ルートディレクトリーで環境初期化を実行します。

```text
source envsetup.sh
```

それから自動的に生成された昼食メニューの破片のプラットホームのための対応するPCBA構成の組合せ番号を選び、コンパイル コマンドを実行して下さい:

```text
make rockchip-pcba
```

コンパイルノートを更新:PCBAソースコードや関連設定項目を変更した場合は、以下のコマンドを実行して、完全な再構築を実行します。

```text
make rockchip-pcba-dirclean
make rockchip-pcba-rebuild
```

4. rootfs.imgファームウェアを生成します。ボードレベルの設定ファイルrockchip_rkxxxx_evb_defconfigに次の構成を追加します。

```text
RK_BUILDROOT_BASE_CFG="rkxxxx_pcba"
```

コンパイルコマンドを実行します。

```text
./build.sh buildroot
```

rootfs.img を生成します。 注意:

1. buildroot/package/rockchip/partinit/partinit.mkファイルを変更し、ln -sユーザデータを削除する必要があります。 このソフトリンクは、userdata ディレクトリに userdata をリンクし、pcba テストプログラムが userdata パーティションによって上書きされるようにします。 このソフトリンクが必要な場合は、pcabのmkファイルを変更し、pcbaテストプログラムを他のディレクトリにインストールする必要があります。

2. コンパイル時に次のエラープロンプトが発生した場合:

```text
processing option: pcba
Skipping build_pcba for missing configs:  RK_CFG_PCBA.
```

デバイス/ロックチップ/を意味します。 Boardconfig.mkボードのレベルの構成ファイルは、同時に変更する必要があります。 RK_ CFG_ PCBA項目を、rk3308プラットフォームなどの特定のプラットフォーム構成に追加します。

```text
export RK_CFG_PCBA=rockchip_rk3308_pcba
```

他のプラットフォームと同様に、ロックチップ_ rkxxxx_ PCBA を十分追加します。

#### 3.3.2 回復にコンパイル {#332-compile-into-recovery}

PCBAテストを容易にし、テストが完了した後に正常なシステムを書き入れるために一度ファームウェアを点滅することによってPCBAテストを終えるために機械が再起動することができます。 PCBAテストプログラムは、テストの回復モードに統合することができます。 初めてのミスックパーティションを更新する必要がある場合(誤ったパーティションにPCBAテストを入力するための特別なコマンドです)、PCBAテストを開始します。詳細なコマンドは図3-7で表示されます。 misc.imgコンテンツはUEまたは他の六角エディタによって変更できます。 RK3308 EVBボードのPCBAテストプログラムは以下の通りです。詳細なPCBA設定ファイルは、以下の図3-3で示します。 設定ファイルは、: /buildroot/configs/rockchip/pcba_test.config rootディレクトリにあります。

![RockchipLinux PCBAテスト開発者ガイド — en 34](/docs/rockchip-linux-pcba/assets/en-p034-figure-01.webp)

図 3-3 回復注の詳細な PCBA 構成: この設定の項目は、RK3308 プラットフォーム プロジェクトのみに適しています。他のプラットフォームの場合、設定の一部がプラットフォームのニーズに応じて追加または削除される可能性があるため、プラットフォームのハードウェアとソフトウェアの設定を適応させます。 回復構成:(回復構成のディレクトリ:buildroot/configs/rockchip_rk3308_recovery_defconfig)

![RockchipLinux PCBAテスト開発者ガイド — en 34](/docs/rockchip-linux-pcba/assets/en-p034-figure-02.webp)

図3-4 上記の図から見たRecoveryの詳細な構成は、回復設定ファイルに含まれるPCBAの詳細な構成です。 プロジェクトルートディレクトリで実行します。

```text
./build.sh recovery
```

コンパイル後の実行ファイルは以下のようになります。

![RockchipLinux PCBAテスト開発者ガイド — en 34](/docs/rockchip-linux-pcba/assets/en-p034-figure-03.webp)

図3-5 PCBAテスト項目コードのコンパイル結果

異なるハードウェア設計により、お客様は、独自のボードレベルの構成に応じて、試験項目コードを exteral/rk_pcba_test に変更する必要があります。 SDK で提供されるコードは RK EVB ボードのみに適応し、一部のテスト項目コードはカスタマイズされたハードウェアには適応できません。 デバイスのPCBAテストコードを変更した場合は、コードを変更した後にSDKプロジェクトルートディレクトリで以下のコマンドを実行してください。

```text
make pcba-rebuild
```

それから./build.sh回復を実行し、./buildroot/output/rockchip_rk3308_recovery/images/ディレクトリにecovery.imgを生成します。rootディレクトリの次のコマンドを実行します。

```text
./mkfirmware.sh
```

ルートディレクトリのrocketdev/の下ですべてのパーティションファームウェアを生成するため。 ファームウェアrecovery.imgを回復パーティションにダウンロードします。 他のプラットフォームのPCBAコンパイル方法は、各プラットフォームのドキュメントを参照してください。 インフォメーション:

1. /buildroot/board/rockchip/rk3308/fs-overlay-pcba/etc にある fstab は不要です。このファイルがあると partinit が生成した fstab を上書きしてしまい、リカバリーモードが正常に動作しなくなるためです。

```text
~/3308/buildroot/board/rockchip/rk3308/fs-overlay-pcba/etc $ ls
asound.conf  init.d  inittab  profile.d
```

2. buildroot/package/rockchip/partinit/partinit.mkファイルは変更され、ln -s userdataデータが削除されるべきであり、このソフトリンクは、userdataパーティションによって上書きされるpcbaテストプログラムを引き起こし、データディレクトリにuserdataをリンクします。 このソフトリンクが必要な場合は、pck mkファイルを変更し、pcbaテストプログラムを他のディレクトリにインストールする必要があります。

3. ビルドルート/パッケージ/ロックチップ/pcba/Config.in と pcba.mk を以下のように変更する必要があります。

![RockchipLinux PCBAテスト開発者ガイド — en 35](/docs/rockchip-linux-pcba/assets/en-p035-figure-01.webp)

図3-6 pcba config と Makefile の修正

変更は、回復モードでデータディレクトリのソフトリンクをユーザデータに削除します。そうしないと、通常のシステムを起動する際にオーディオ再生機能に影響します。 データをディレクトリを再作成し、userdataディレクトリで生成されたバイナリプログラムをデータディレクトリにコピーします。

4. PCBAは回復でテストされます。 誤ったパーティションは、misc.img og pcbaテストコマンドでダウンロードする必要があります。

5. 図3-7 で示すように、誤りの pcba のコマンド形式:

![RockchipLinux PCBAテスト開発者ガイド — en 36](/docs/rockchip-linux-pcba/assets/en-p036-figure-01.webp)

図 3-7 misc.img で PCBA テストのコマンド フォーマット

5. PCBAテストツールの終了は「needreboot」を構成しなければなりません。JSONファイルではtrueです。 試験完了後、デバイスにリブート情報を送信します。 メッセージを受信した後、デバイスは、誤ったパーティションでfactory_pcba_testコマンドをクリアし、次の回復モードでユーザーパーティション(ユーザデータパーティション)をフォーマットし、通常のシステムを入力するために使用されるwipe_allコマンドにリセットします。 以下は、「needreboot」を含む「メタ」構成です。

```text
"meta": {
    "version": "1.0",
    "author": "rockchip_dep3",
    "description": "PCBA Motherboard Functional Testing Configuration",
    "needreboot": true
},
```

6. echo_pcbatest_server.c を修正。 試験パスをするときは、デバイスを再起動するように準備します。 以下に示すようにexit_pcba_test_modeインターフェイスは、回復モードの判断を加え、工場コマンドをリセットします(socでwipe_allコマンドを書きます)、再起動し、ユーザーパーティションをフォーマットし、通常のシステムを入力するための回復モードを入力します。

![RockchipLinux PCBAテスト開発者ガイド — en 36](/docs/rockchip-linux-pcba/assets/en-p036-figure-02.webp)

図3-9 echo_pcbatest_server.cの修正

7. 録音試験で遭遇する可能性のある問題

PCBA 録画テストに 2 チャンネル以上がある場合、例えば、次のコマンドを使用してレコードを録音します。

```text
arecord -Dhw:0,0 -f S16_LE -r 48000 -c 4 /tmp/record.wav
```

4チャンネル録画は、ここで使用されましたが、結果は2つのチャネルデータのみである可能性があります。 このケースが起きた場合は、Buildroot/configs/rockchip/audio.config の構成を確認してください。 BR2_PACKAGE_PULSEAUDIO=y と BR2_PACKAGE_PULSEAUDIO_DAEMON=y はオフにする必要があります。

```text
buildroot/configs$ git diff rockchip
diff --git a/configs/rockchip/audio.config b/configs/rockchip/audio.config
index 8cf1207..f23cb5a 100644
--- a/configs/rockchip/audio.config
+++ b/configs/rockchip/audio.config
@@ -8,8 +8,8 @@ BR2_PACKAGE_ALSA_UTILS_ALSACONF=y
 BR2_PACKAGE_ALSA_UTILS_AMIXER=y
 BR2_PACKAGE_ALSA_UTILS_APLAY=y
 BR2_PACKAGE_LIBMAD=y
-BR2_PACKAGE_PULSEAUDIO=y
-BR2_PACKAGE_PULSEAUDIO_DAEMON=y
+#BR2_PACKAGE_PULSEAUDIO=y
+#BR2_PACKAGE_PULSEAUDIO_DAEMON=y

 # Copy alas configs
 BR2_PACKAGE_ALSA_CONFIG=y
```

## 4. . PCBAテストとスクリーン {#4-pcba-test-with-screen}

画面で表示するRKプラットフォームの一部がサポートされます。 そのため、PCなしでPCBAテストでは、RKの他のプラットフォームで実行されているAndroid PCBAテストと同様に、PCBAテスト項目とテスト結果を画面に直接表示することができます。 本件ではPCBAテストを実装します。 画面でLinuxシステムの下でPCBAテストを記述する例として、PX3-SEプラットフォームをとります。 プラットフォームの差が異なるため、ユーザーは自分のプラットフォームに応じて対応する設定を調整する必要があります。

### 4.1 テスト コード {#41-test-code}

すべてのPCBAテストコードと画面上の表示コードは、外部/rk_pcba_testディレクトリにあります。 Linuxプラットフォーム用のPCBAテストコードは、設定ファイルrk_pcba_test/test_config.cfgを利用して、Androidプラットフォームからのテストアプローチを継承し、どのテスト項目が実行され、表示されるべきかを指定する。 特定のテスト項目の詳細については、test_config.cfg内のテストモジュール構成例を参照してください。 カスタマイズしたテスト項目を追加するには、rk_pcba_test/pcba_minuiディレクトリからテンプレートとしてテストケースを使うこともできます。

独自のテスト項目コードを継承して書きます。 完了後、ビルドに含めるためにcMakeList.txtに追加してください。

### 4.2 コンパイルと構成の紹介 {#42-compilation-and-configuration-introduction}

Buildroot の PCBA パッケージの構成ファイル: buildroot/package/rockchip/rockchip-pcba/Config.in ファイル:

```text
config BR2_PACKAGE_PCBA
    bool "Rockchip pcba test"
    help
      Rockchip pcba test.

if BR2_PACKAGE_PCBA

config BR2_PACKAGE_PCBA_SCREEN
    bool "pcba with screen"
    select BR2_PACKAGE_LIBDRM
    select BR2_PACKAGE_LIBPNG
    select BR2_PACKAGE_LIBPTHREAD_STUBS
    select BR2_PACKAGE_LIBZIP
    help
      Enable screen support for PCBA testing.
      Note: This will automatically enable the required graphics
      libraries (libdrm, libpng, libzip) and threading support.

endif
```

機能記述: RockchipPCBAテスト プログラムの統合の条件別な依存関係: BR2_PACKAGE_PCBA_SCREENが有効になったとき、 依存パッケージが自動的に選択されます: - BR2_PACKAGE_LIBDRM : ダイレクトレンダリングマネージャグラフィックスライブラリ - BR2_PACKAGE_LIBPNG : PNG画像処理ライブラリ - BR2_PACKAGE_LIBPTHREAD_STUBS : POSIXスレッド互換性ライブラリ - BR2_PACKAGE_LIBZIP : ZIP圧縮ファイル処理ライブラリ buildroot/package/rockchip/rockchip-pcba/rockchip-pcba.mkの解説 :

```text
################################################################################
#
# rockchip-pcba project
#
################################################################################

ROCKCHIP_PCBA_SITE = $(TOPDIR)/../external/rk_pcba_test
ROCKCHIP_PCBA_SITE_METHOD = local

ifeq ($(BR2_PACKAGE_PCBA_SCREEN),y)
ROCKCHIP_PCBA_CONF_OPTS = -DROCKCHIP_PCBA_WITH_UI=ON
```

```text
ROCKCHIP_PCBA_DEPENDENCIES = zlib libpthread-stubs libpng libdrm
endif

define ROCKCHIP_PCBA_INSTALL_TARGET_CMDS
    $(INSTALL) -d -m 0755 $(TARGET_DIR)/data
    $(INSTALL) -D -m 0755 $(@D)/rk_pcba_test/* $(TARGET_DIR)/data
endef

$(eval $(cmake-package))
```

この .mk ファイルでは、configs ディレクトリに指定されたプラットフォーム構成に基づいて、対応する PCBA 構成マクロを定義します。 説明: 画面装備の PCBA テストが設定されている場合 (つまり、 BR2_PACKAGE_PCBA_SCREEN=y ), PCBA の設定は、PCBA_WITH_UI を定義します。 また、関連するライブラリの依存関係を定義します。: zlib, libpthread-stubs, libpng, libdrm. 注意: PCBA_CONF_OPTS と PCBA_DEPENDENCIES は mk ファイル固有の構文を表しています。 現在のプラットフォームが、スクリーン搭載のPCBAテストのサポートが必要な場合は、このrockchip-pcba.mkファイルで他のプラットフォームに使用されるアプローチに従って、プラットフォームの定義を追加します。 .mk ファイルは、configs の構成ファイル内のプラットフォーム設定の定義に基づいて、対応する PCBA 構成マクロを定義します。

```text
ifeq ($(BR2_PACKAGE_PX3SE),y)
ifeq ($(BR2_PACKAGE_PCBA_SCREEN),y)
PCBA_CONF_OPTS = -DPCBA_WITH_UI=ON
PCBA_DEPENDENCIES = zlib libpthread-stubs libpng libdrm
endif
PCBA_CONF_OPTS += -DPCBA_PX3SE=ON
endif
```

Note: PX3-SEプラットフォームが定義されている場合、つまり、BR2_PACKAGE_PX3SE=y と、画面表示によるPCBAテストが構成されていると、すなわち、BR2_PACKAGE_PCBA_SCREEN=y、PCBAの構成項目はPCBA_WITH_UIを定義し、依存ライブラリzlib libpthread-stubs libdrmを同時に定義します。 PX3-SEプラットフォームを定義する限り、設定項目はPCBA_PX3SEマクロを定義します。 Note: PCBA_CONF_OPTS と PCBA_DEPENDENCIES は mk ファイル内のユニークな構文です。 プラットフォームが画面でPCBAテストをサポートする必要がある場合は、pcba.mkファイルの他のプラットフォームの定義に従い、プラットフォームの定義を追加します。 configs/rockchip_px3se_pcba_defconfig のキー構成は以下の通りです。

```text
#include "base/pcba.config"
......
BR2_PACKAGE_PX3SE=y
BR2_PACKAGE_PCBA_SCREEN=y
......
```

### 4.3 実行 {#43-execution}

board/rockchip/px3se/fs-overlay-pcba/data/RkLunch.sh をご覧ください

```text
#! /bin/sh
if [ -f "pcba-core" ]; then
pcba-core &
fi

echo_pcbatest_server &
echo_auto_test echo_wlan_test &
echo_auto_test echo_bt_test &
echo_auto_test echo_ddr_test &
echo_auto_test echo_emmc_test &
echo_auto_test echo_rtc_test &

board/rockchip/px3se/fs-overlay-pcba/etc/init.d/S98_lunch_init
source /etc/profile.d/RkEnv.sh

case "$1" in
  start)
        source /data/RkLunch.sh
        printf "insmod vcodec service...\n"
        insmod /system/etc/firmware/vcodec_service.ko
        ;;
  stop)
        printf "stop finished\n"
        ;;
  *)
        echo "Usage: $0 {start|stop}"
        exit 1
        ;;
esac
exit 0
```

起動初期化スクリプトでRkLunch.shを置き、起動後のバックグラウンドでpcba-coreや他のブートテスト項目を実行します。

## 5. .. エクステンション {#5-appendix}

### 5.1 一般的なエラーのまとめ {#51-summary-of-common-errors}

#### 5.1.1 PCBAツールエラーを開く {#511-opening-pcba-tool-error}

図5-1に示すように、ツールが開くと、次のエラー「RKupdate dllの初期化」がプロンプトされます。

![RockchipLinux PCBAテスト開発者ガイド — en 41](/docs/rockchip-linux-pcba/assets/en-p041-figure-01.webp)

図5-1 PCBAツールエラー解析を開く:このエラーは、ツールをインストールするときに間違ったファイルパス構成によって引き起こされます。 ソリューション: ツールのインストールディレクトリの下の図のように、config.iniを開き、現在のツールインストールディレクトリとして、LogPathとTestPathのパスを変更します。 例えば、このツールのインストールパスはD:\ROCKCHIP\PCBAToolディレクトリにあります。 ログパス= D:\ROCKCHIP\PCBAToo\Log\ Set TestPath=D:\ROCKCHIP\PCBAToo\test\

![RockchipLinux PCBAテスト開発者ガイド — en 41](/docs/rockchip-linux-pcba/assets/en-p041-figure-02.webp)

図 5-2 pcba config.ini 構成ファイル

#### 5.1.2 フォワードフェイル {#512-adb-forward-fail}

図5-3に示すように、ツールはツールを開くと「前方失敗」を促します。

![RockchipLinux PCBAテスト開発者ガイド — en 42](/docs/rockchip-linux-pcba/assets/en-p042-figure-01.webp)

図5-3 adbフォワードフェイル分析:この問題の理由は、ADBが複数のデバイスを認識し、ツールが適切にADBプログラムを起動し、サービスを開始するのに失敗する可能性がある。 ソリューション: PC のコマンドウィンドウを開き、CMD ウィンドウの adb ツールのインストールパスに cd を開きます。 複数のデバイスが接続されているか確認するために「adb デバイス」コマンドを実行します。 PCに接続されている複数のデバイスがある場合、この問題を解決するために他のデバイスをプラグ解除します。 または adb サービスを終了し、それを再オープンします。 CMDコマンドラインで次のコマンドを実行します。

```text
adb kill-server
adb start-server
```

あとでお試しください。

#### 5.1.3 ウィンドウ10の下のデバイスを接続できません {#513-unable-to-connect-device-under-window-10}

Window 10 の PCBA テスト ツールを実行すると、デバイスに正しく接続されていない ADB デバイスに遭遇する場合があります。 この問題の理由は、システムとの互換性があります。 ソリューションは、win7 互換モードを使用してテストプログラムを開くことを試みることです。 ツールアイコンの右クリック --&gt; プロパティ -&gt; 互換性タブ --&gt; 「互換性モードでこのプログラムを実行します。」

![RockchipLinux PCBAテスト開発者ガイド — en 43](/docs/rockchip-linux-pcba/assets/en-p043-figure-01.webp)

図5-4 デバイスは、Win 10システムの下で適切に接続できません

#### 5.1.4 ファイルの失敗をアップロード {#514-upload-file-fail}

「ファイルが失敗」ダイアログが表示された場合、PCBAのテストサービスプログラムecho_pcbatest_serverが現在のシステム上で正常に動作していないため、ローカルADBからデバイスにバイナリをプッシュしようとするツールを引き起こしますが、ローカルツールのインストールディレクトリの「テスト」ディレクトリにこのファイルがないので、このエラーダイアログが報告されます。 ソリューション:デバイスの設定を必ず確認して、以下の点を確認してください。

1. デバイスの /data ディレクトリにある "echo_pcbatest_server" と他のテスト項目の bin プログラムがすべてあります。

2. PCBAテスト関連サービスプログラムと自動テスト項目は、システムから正常に開始されます。

## 中国語ベースライン、英語および旧式の和解 {#chinese-baseline-english-and-older-source-reconciliation}

- 主要なソースは V1.2.0 のツール V1.7 です。 応用注はV1.1.2、用具V1.6です。 新しくなったソースは、EMMC、RTC、自動CAMERAの説明、JSONメタ/test_group/mes_config、およびv143 MFCでVS2022を追加します。 旧ワークフローでは、VS2008 SP1 とチェックボックスのセレクションを config.ini に自動ロードして次の起動時に使用しています。 これらは、別々の世代です。
- 英語は古いカメラボタンセクション1.4.3を保持し、中国で削除されます。 中国の再起動は1.4.3です。 歴史ある英語素材として、ここをそのままに保管します。 Dev_Plateform、V4l2_testおよびnv12_to_bmp_mainは古いボタンを心配します。 新型自動カメラテストでは、v4l2_capture.shとphoto_check.shを使用しています。 カムデータが保持されず、未使用。
- 古い再起動チェックボックスはデフォルトで無効化され、FAEから入手できる固定パスワードで保護されています。 新規設定はJSONのrebootです。 system_a/system_b A/B は、ユニバーサルArmSoMレイアウトではなく、ソースレイアウトです。
- 新しいスタンドアローンビルドは、ロックチップ-pcba、ロックチップ-pcba-dirclean、ロックチップ-pcba-rebuild、./build.shビルドルートを作ります。 古いコマンドは、pcba を作る、pcba-dirclean を作る、pcba-rebuild と ./build.sh pcba を作る。 古いRK3308は、ビルドルート/出力/rockchip_rk3308_pcba /画像/には、rootfs.cpio、rootfs.cpio.gz、rootfs.ext2およびrootfs.squashfsが含まれます。 単にpcba.imgではなく、ファイルシステムのための適切なフルルートイメージを選択します。
- 古いオーバーレイワークフローでは、BR2_ROOTFS_OVERLAY と BR2_PACKAGE_PCBA が必要です。 基板/ロックチップ/rkxxxx/fs-overlay-pcbaが不在の場合、RK3308のコピーを適応させます。 data/RkLunch.shは、起動時にテストサービスを開始するために、etc/init.d/S98_lunch_initを介して含まれています。 旧パスが現在のSDKに合致しないようにしてください。
- 中国の回復はターゲットのbuildroot/package/rockchip/rockchip-pcba/{Config.in、rockchip-pcba.mk}を変えます;英語はpcba/{Config.in、pcba.mk}を保持します。 中国語は正しくrecovery.imgおよびrockdev/の名前をつけます;英語はecovery.imgおよびrocketdev/を印刷します。 中国語は、これらの違いの参考文献です。
- 英語の章4は、更新された汎用構成とともに、古いPX3-SEマクロを保持します。 歴史条件マクロには、PCBA_PX3SE、PCBA_3308、PCBA_3229GVAなどがあります。 古いPX3-SEリングマイク例は、echo_ringmic_test.cを構築し、rk_pcba_test/libmictest.soをリンクします。 任意のボードのサポートは確立しません。
- プロトコルヘッダは、JSON が Type を使用する TPYE をスペルします。 EXIT の成功は、リソース内の RES ではなく CMD を使用します。 KEY_test、KEY-TEST、key_testは異なる;実装を検証します。 VERIFYは、テーブルのテスト完了と結果の確認を例に示します。 PDF抽出器のクリップされた列なしで9つのプロトコルテーブルを再構築しました。
- ロードテキストはテストリストパート3を呼び出します。インターフェイスの概要はそれをパート2に呼び出します。 プライベートネットワークアドレス、MESサーバー、アカウントフィールドはソースの例のみでアクセスできませんでした。 中国の製品表はRK3358を綴ります。これはRK3588に静かに変更されるのではなく、保持されます。 SDK に対する識別子とプラットフォームのサポートをチェックします。

中国のBluetoothの例は、Bluetoothの電力をサイクルする古いプラットフォームとしてRK3229GVA、PX3-SEおよびRK3308を識別します。 RK3328、RK3326、RK3358およびPX30は、そのサイクルなしでブートでファームウェアをロードする新しい例です。 ソース固有の例です。

{% endraw %}
