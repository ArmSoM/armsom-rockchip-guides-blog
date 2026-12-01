---
title: RKNNボードプロキシ:セットアップ、デプロイメント、ミニランタイム
description: RKNNボードプロキシ:セットアップ、デプロイメント、ミニランタイム
excerpt: RKNNボードプロキシ:セットアップ、デプロイメント、ミニランタイム
translation_key: rknn-server-proxy
slug: rknn-server-proxy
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

ソース:英語の原文や数字なしのローカル中国語rknn_server_proxy.md、英語、ロシア語、ドイツ語は完全な翻訳です。 セクション1は、librknnrt.soのアプリケータビリティに関するセクション4を矛盾します。 FAQ 4 は /usr/bin のどのセクション 4.3 が /oem/usr/bin を使用する;実際のインストールパスを確認します。 4.4 見出しレベルとマルフォーメードのダンプリセットコードフェンスは、コマンドを変更することなく修復されました。 ソースには、ランタイム/アドブドの交換、サービス停止、再起動およびSELinuxの執行を無効にする;これらを独立した開発環境で評価し、生産構成のアドバイスとしてではなく。

[ArmSoM Docs](https://docs.armsom.org/)・[Rockchipソース](https://github.com/airockchip/rknn-toolkit2/blob/master/doc/CN/rknn_server_proxy.md)


<div class="series-navigation" aria-label="Board debugging series" markdown="1">

板ダバッギングシリーズ・1/3

**RKNNボードプロキシ:セットアップ、デプロイメント、ミニランタイム**

[RKNNボードのデバッグ: 有効化、検査、リセットログ](/ja/articles/rknn-server-logging/)

[RKNN トラブルシューティング:接続、メモリ、ストレージ、権限](/ja/articles/rknn-server-troubleshooting/)

</div>

{% raw %}

## 1. . 基板デバッグ入門 {#1-introduction-to-board-debugging}
RKNN Toolkit2 ボードのデバッグは、一般的には、rknn_server と librknnrt.so/librknnmrt.so をボードに更新し、手動で rknn_server を起動する必要があります。
rknn_serverの背景プロキシは、USB経由でPCから送信されたプロトコルを受信し、対応するボードランタイムインターフェイスを呼び出し、PCに結果を返します。

- librknnrt.so: ボード側RKNPUランタイムライブラリ。 中国語のソースは文字通り「非RV1103/RV1106/RV1103Bのプラットホームには適用されません」と言います。これは後工程と競合します。 実際のSDKに対するチェックについては、こちらで矛盾が保持されます。
- librknnmrt.so: RKNPU のランタイム・ライブラリは、RV1103/RV1106/RV1103B/RV1126B のために特別に使用されます。

起動後、ps を使用して rknn_server が既に実行されているかどうかを確認します。 つまり、手動起動が不要なので、手動で起動します。

## 2. . 環境の要件 {#2-environment-requirements}
### 2.1 ハードウェア {#21-hardware}
ソースは、RV1103、RV1103B、RV1106、RV1126B、RK3562、RK3566、RK3568、RK3576およびRK3588家族をカバーしています。

### 2.2 ソフトウェア {#22-software}
- ダイナミックシェイプ RKNN 入力モデルは、rknn_server と RKNPU のランタイム >=1.5.0 が必要です。
- より大きいモデル 2GB は rknn_server >=2.0.0b0 を要求します。
- RV1103/RV1106/RV1103B、rknn_server >=2.1.0などの小規模なプラットフォームで推奨します。

## 3. . rknn_serverの場所 {#3-rknn_server-locations}
rknn_serverはランタイムの下に保存されます。 ボードのオペレーティングシステムとチップに合ったバージョンを選択します。
### 3.1 Androidの {#31-android}

| ソリューション | パス |
| --- | --- |
| 32ビットのアンドロイド | 実行時間/アンドロイド/rknn_server/腕/rknn_server |
| 64ビットのアンドロイド | 実行時間/アンドロイド/rknn_server/arm64/rknn_server |

### 3.2 Linuxの {#32-linux}

| チップ | ソリューション | パス |
| --- | --- | --- |
| RV1103/RV1106/RV1103B | 32ビットLinux | 実行時間/Linux/rknn_server/armhf-uclibc/usr/bin/rknn_server |
| その他のチップ | 32ビットLinux | 実行時間/Linux/rknn_server/armhf/usr/bin/rknn_server |
| その他のチップ | 64ビットLinux | 実行時間/Linux/rknn_server/aarch64/usr/bin/rknn_server |

## 4. . スタートアップ {#4-startup}
### 4.1 Androidの {#41-android}
rknpu2プロジェクトのルートから、PC上で以下の操作を実行してプロキシを開始します。
1. システムパーティションをマウントして書き込み可能であるようにします。

```
adb root && adb remount
```

2. プロキシプログラムを更新します。

```
// 64-bit Android系统
adb push runtime/Android/rknn_server/arm64/rknn_server /vendor/bin/
// 32-bit Android系统
adb push runtime/Android/rknn_server/arm/rknn_server /vendor/bin/
```

3. RKNPU のランタイムライブラリを更新します。

```
// 64-bit Android系统
adb push runtime/Android/librknn_api/arm64-v8a/librknnrt.so /vendor/lib64
// 32-bit Android系统
adb push runtime/Android/librknn_api/armeabi-v7a/librknnrt.so /vendor/lib
```

4. プロキシ実行可能な権限を変更します。

```
adb shell chmod +x /vendor/bin/rknn_server
```

5. プロキシサービスを開始する。

```
adb shell "killall rknn_server"
adb shell "nohup /vendor/bin/rknn_server >/dev/null"&
```

6. プロキシサービスが正常に開始したことを確認してください。

```
adb shell ps -ef|grep rknn_server
```

`rknn_server` のプロセス ID をチェックします。 その存在は、成功したスタートアップを示しています。 ボードシェルを`adb shell`で入力し、以下のように手動でサービスを開始してください。

```
nohup /vendor/bin/rknn_server > /dev/null&
```

### 4.2 Linux、RV1103/RV1106/RV1103Bを除く {#42-linux-excluding-rv1103rv1106rv1103b}
1. プロキシプログラムを更新します。

```
// 64-bit Linux系统
adb push runtime/Linux/rknn_server/aarch64/usr/bin/rknn_server /usr/bin/
// 32-bit Linux系统
adb push runtime/Linux/rknn_server/armhf/usr/bin/rknn_server /usr/bin/
```

2. RKNPU のランタイムライブラリを更新します。

```
// 64-bit Linux系统
adb push runtime/Linux/librknn_api/aarch64/librknnrt.so /usr/lib
// 32-bit Linux系统
adb push runtime/Linux/librknn_api/armhf/librknnrt.so /usr/lib
```

3. プロキシ実行可能な権限を変更します。

```
adb shell chmod +x /usr/bin/rknn_server
```

4. プロキシサービスを開始する。

```
adb shell "killall rknn_server"
adb shell "nohup /usr/bin/rknn_server >/dev/null"&
```

5. プロキシサービスが正常に開始したことを確認してください。

```
adb shell ps -ef|grep rknn_server
```

`rknn_server` のプロセス ID をチェックします。 その存在は、成功したスタートアップを示しています。 ボードシェルを`adb shell`で入力し、以下のように手動でサービスを開始してください。

```
nohup /usr/bin/rknn_server > /dev/null&
```

### 4.3 Linux で RV1103/RV1106/RV1103B {#43-linux-on-rv1103rv1106rv1103b}
これらのプラットフォームは、Armhf-uclibc から librknnmrt.so と rknn_server を使用します。
1. プロキシプログラムを更新します。

```
adb push runtime/Linux/rknn_server/armhf-uclibc/usr/bin/rknn_server /oem/usr/bin
```

2. RKNPU のランタイムライブラリを更新します。

```
adb push runtime/Linux/librknn_api/armhf-uclibc/librknnmrt.so /oem/usr/lib
```

3. プロキシ実行可能な権限を変更します。

```
adb shell chmod +x /oem/usr/bin/rknn_server
```

4. プロキシサービスを開始する。

```
adb shell "killall rknn_server"
adb shell "nohup /oem/usr/bin/rknn_server >/dev/null"&
```

5. プロキシサービスが正常に開始したことを確認してください。

```
adb shell ps |grep rknn_server
```

`rknn_server` のプロセス ID をチェックします。 その存在は、成功したスタートアップを示しています。 ボードシェルを`adb shell`で入力し、以下のように手動でサービスを開始してください。

```
nohup /oem/usr/bin/rknn_server > /dev/null&
```

### 4.4 ミニランタイムの使用 {#44-using-mini-runtime}
ソースは、RV1126Bのミニランタイムサポートも提供しています。 RV1126B で使うには、モデル変換時に rknn-toolkit2 でミニ ルンを有効にします。

```python
rknn.config(target_platform=_target_platform, mini_rknn=True)
```

librknnmrt.soをボードにプッシュ:

```shell
// 64-bit Linux系统
adb push runtime/Linux/librknn_api/aarch64/librknnmrt.so /oem/usr/lib
// 32-bit Linux系统
adb push runtime/Linux/librknn_api/armhf/librknnmrt.so /oem/usr/lib
```

上記にマッチしたrknn_serverをプッシュして起動して、ボードデバッグを有効にします。 サーバ接続が失敗した場合は、adbd を更新し、FAQ を参照してください。

{% endraw %}
