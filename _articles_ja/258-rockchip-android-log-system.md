---
title: RockchipのAndroidログシステム:例外、カーネルパニックおよびログ管理
description: RockchipのAndroidログシステム:例外、カーネルパニックおよびログ管理
excerpt: RockchipのAndroidログシステム:例外、カーネルパニックおよびログ管理
translation_key: 258-rockchip-android-log-system
slug: 258-rockchip-android-log-system
lang: ja
date: '2026-10-26'
author: ArmSoM 編集部 · Rockchip 資料に基づく
category: android
products: []
tags:
- ArmSoM
- Rockchip
- アンドロイド
- ログアウト
- パンティック
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

# RockchipのAndroidログシステム:例外、カーネルパニックおよびログ管理

ArmSoMプラットフォーム参照: 8ページRockchipAndroid LOGシステム導入の完全な技術的コンテンツ。 ファイル名には言語の接尾辞はありませんが、テキストは中国語です。別の英語ソースはありません。 英語、ロシア語、ドイツ語は、中国語で4つのオリジナルスクリーンショットをローカライズした手順で使用して、完全な翻訳です。 カバーは、最後の内部技術バージョンがv1.2.0である間V1.1.0を言います。この不透明度は保持され、実際の体が使用されます。 以下の表は、すべてのArmSoMボードのソーススコープ、検証されていないサポートを述べています。

| 製品 | カーネル |
| --- | --- |
| ALL | linux-5.10の特長 |

## RK LOGシステム概要 {#rk-log-system-overview}

RK Logは、以下のニーズに対応できるよう設計したイベントトリガーローギングシステムです。

1. ユーザビルドで動作します。 例外が発生したときに、過度のログを避けるために、例外ログが生成されます。 ブートレコードは以下に個別に記述されます。

2. カーネルのパニックと再起動後、前のパニックからカーネル情報を保存します。

3. Androidが起動したら、システムクラッシュ、ANR、watchdog、Lowmem、TombstoneなどのAndroid例外のログをキャプチャします。

4. `/data/user_de/0/com.android.shell/files/bugreports`にログが保存されます。 それらを adb を通して引き受けるか、または USB ドライブか SD カードにコピーして下さい。 USB/SD のコピーには、ネイティブ Android ファイル アプリケーションを使用します。 開発者のオプションを最初に有効化し、元のスクリーンショットを以下に追従します。

ステップ1: [設定]を開き、ストレージを選択します。

![ステップ1: \[設定\]を開き、ストレージを選択します。](/assets/localized/figures/en/b7d1c306bb5e9000b543.webp)

ステップ2:ストレージで、ドキュメントとその他のドキュメントを参照するを選択します。

![ステップ2:ストレージで、ドキュメントとその他のドキュメントを参照するを選択します。](/assets/localized/figures/en/80d9fb4d5eead9043c4c.webp)

ステップ3: Documents で、左から左上のメニューボタンまたはスワイプをタップしてメニューを開きます。

![ステップ3: Documents で、左から左上のメニューボタンまたはスワイプをタップしてメニューを開きます。](/assets/localized/figures/en/0f4a891fcb29fbfe8aa7.webp)

ステップ4: キャプチャされたログをリストするためにバグレポートを選択します。 ファイルの管理者は、それらをコピーまたは削除することができます。 削除する前に必要なログのエクスポートを検証します。

![ステップ4: キャプチャされたログをリストするためにバグレポートを選択します。 ファイルの管理者は、それらをコピーまたは削除することができます。 削除する前に必要なログのエクスポートを検証します。](/docs/rockchip-android-log-system/assets/unspecified-p006-figure-01.webp)

5. ルートディレクトリの`bugreports`シンボルリンクは`/data/user_de/0/com.android.shell/files/bugreports`に点在しているので、`/bugreports/`を経由して直接ファイルを取得できます。

```text
rk3588_s:/ $ ls bugreports -l
lrw-r--r-- 1 root root 50 2022-09-16 07:36 bugreports -> /data/user_de/0/com.android.shell/files/bugreports
```

## 使用法ガイド {#usage-guide}

それぞれの例外は、名前が日付で始まるZIPファイルを作成します。 最近トリガーされたログを見つけるために時間ごとにソートします。例えば:

```text
rk3588_s:/ $ ls bugreports/
2023-03-14-10-04-27-SYSTEM_BOOT.zip  2023-03-14-10-04-30-TOMBSTONE.zip
2023-03-14-10-04-34-TOMBSTONE.zip  2023-03-14-10-04-39-system_app_crash.zip
```

### ブートとAndroidの再起動 {#boot-and-android-restart}

デバイスが起動したときに起動ログが生成されます。

```text
rk3588_s:/ $ ls bugreports/
2023-03-14-10-04-27-SYSTEM_BOOT.zip
```

このファイルが現在のブートセッションに属した後に日付を付けられたファイル。 Android が再起動すると、その名前に SYSTEM_RESTART を含むファイルが生成されます。

```text
rk3588_s:/ $ ls bugreports/
2023-03-14-09-12-03-SYSTEM_RESTART.zip
```

これらのファイル名は、システムが起動したときに、Androidが再起動したときに識別されます。

### カーネルの再起動とハング {#kernel-reboot-and-hangs}

カーネルでは、フォーカスが再起動してハングします。 RK のデフォルトでは、ソースで説明されている, セグメントの欠陥などいくつかの状況だけ, パンクや再起動を引き起こします; ハードロック, ソフトロックまたは rcu の屋台は、システムが空腹のままにすることができます. シリアル接続が利用可能な場合は、その中のfiqツールを使用してより多くのログを収集します。 それ以外の場合は、ソースは、次のオプションを有効にしてログを再起動し、収集することを推奨します。

```diff
+CONFIG_BOOTPARAM_HUNG_TASK_PANIC=y
+CONFIG_BOOTPARAM_SOFTLOCKUP_PANIC=y
+CONFIG_BOOTPARAM_HARDLOCKUP_PANIC=y
+CONFIG_BOOTPARAM_RCU_STALL_PANIC=y
```

ソースで説明するパッチとSDKは、ユーザビルドのみでデフォルトでこれらのオプションを有効にします。 ユーザデバッグビルドで有効化するには、関連するオプションを `arch/arm64/configs/rockchip_defconfig` に追加します。 例外をキャプチャした例:

```text
rk3588_s:/ $ ls bugreports/
2022-09-24-09-58-10-kernel_panic.zip
```

このアーカイブには、カーネルのパニックログが含まれている。

### Android例外タイプ {#android-exception-types}

| 例外 | 意味 |
| --- | --- |
| TOMBSTONE | ネイティブレイヤーのクラッシュ |
| system_server_crash | システムサービスクラッシュ |
| system_server_anr | システムサービス ANR |
| system_server_lowmem | 低い記憶 |
| system_server_watchdog | system_server Watchdog 例外 |
| SYSTEM_RESTART | Androidの再起動 |
| system_app_crash | システムアプリの電源クローズ |
| system_app_anr | システムアプリ ANR |
| system_server_wtf | 重度のAndroidフレームワークのエラー。 wtfは、Terrible Failureの意味 |
| data_app_anr | ユーザインストールアプリで ANR |
| data_app_crash | ユーザインストールアプリでクラッシュ |
| data_app_wtf | wtf をユーザインストールしたアプリで |

`persist.sys.rklog.level` プロパティは例外が捕捉されるように制御します。 0 の値は Android レイヤー例外ログを無効化し、カーネルのパニック例外ログのみを残します。 デフォルトは7です。 定義は続きます:

```c
enum {
    DROPBOX_SYSTEM_SERVER_CRASH = 1,
    DROPBOX_SYSTEM_SERVER_ANR = 2,
    DROPBOX_SYSTEM_SERVER_LOWMEM = 3,
    DROPBOX_SYSTEM_SERVER_WATCHDOG = 4,
    DROPBOX_SYSTEM_RESTART = 5,
    DROPBOX_SYSTEM_APP_CRASH = 6,
    DROPBOX_SYSTEM_APP_ANR = 7,
    DROPBOX_SYSTEM_SERVER_WTF = 8,
    DROPBOX_SYSTEM_APP_WTF = 9,
    DROPBOX_DATA_APP_ANR = 10,
    DROPBOX_DATA_APP_CRASH =11,
    DROPBOX_DATA_APP_WTF = 12,
    DROPBOX_MAX_ENTRY,
};
```

`persist.sys.rklog.level=7`は、DROPBOX_SYSTEM_APP_ANRと前回式で動作する振幅: 注文したしきい値がビットマスクではなく、. `persist.sys.rklog.level=0` がなければ、墓石はデフォルトでトリガーします。 また、その定義は、ソースのproseに別々にリストされていないDROPBOX_SYSTEM_APP_WTF=9が含まれています。 例外タイプは、ログファイル名に含まれています。例えば:

```text
2022-09-24-09-58-17-SYSTEM_BOOT.zip     2022-09-24-09-58-10-kernel_panic.zip
2022-09-24-09-55-10-system_app_crash.zip   2022-09-24-09-58-24-system_app_crash.zip
2022-09-24-09-55-16-system_app_crash.zip   2022-09-24-10-01-24-system_app_crash.zip
```

### ストレージの制限とクリーンアップ {#storage-limit-and-cleanup}

`/data/user_de/0/com.android.shell/files/bugreports`に残ります。 ソースは、このロギングシステムによって生成されたファイルのサイズを約300Mに制限します。 M の `dumpstate.max_log_size` を使用してそれを構成する; 200 は 200M を意味します。 `frameworks/native/cmds/dumpstate/dumpstate.rc` のデフォルトプロパティを変更します。 上限を超えたときに最も古いログが削除されます。 ファイル名の日付でログをフィルタリングします。 ソースは、必要なログを取得した後、ディレクトリをクリアすることを推奨します。最初にエクスポートされたファイルが完了し、必要なバックアップを保持していることを検証します。

### 繰り返し例外の重複排除 {#repeated-exception-deduplication}

再発例外から過度のログを避けるため、現在の起動時に同じ例外が発生したかを確認します。 すると、別のログを生成するのに5分前に待機します。 例えば、同じ位置を指す同じsystem_server_wtfの誤差は5分以内に1つのログだけ生成します。

## スコープと注意事項 {#scope-and-precautions}

これらの動作とデフォルトは、すべてのAndroidまたはArmSoMファームウェアではなく、SDK/パッチおよびlinux-5.10のソースに属しています。 慌てたオプションは、いくつかのハングを再起動に変えます, 可用性に影響を与えると、潜在的に未保存のデータを失う; マッチングカーネルに対して検証. 設定ブロックマークに`+`のサインをリードすると、オプション名の一部ではなくパッチラインが追加されました。 ログには、デバイス識別子、アプリケーションデータ、その他の機密情報が含まれる場合があります。エクスポートまたは共有する前に、それらをレビューおよび保護します。 構成変更、欠陥の注入、ファイル削除またはハードウェアテストは行いません。

[Rockchip](https://www.rock-chips.com/)・[ArmSoM](https://docs.armsom.org/)

{% endraw %}
