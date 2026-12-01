---
title: 'RKNN ボードのデバッグ: 有効化、点検およびリセット ログ'
description: 'RKNN ボードのデバッグ: 有効化、点検およびリセット ログ'
excerpt: 'RKNN ボードのデバッグ: 有効化、点検およびリセット ログ'
translation_key: rknn-server-logging
slug: rknn-server-logging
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

板ダバッギングシリーズ・2/3

[RKNNボードプロキシ:セットアップ、デプロイメント、ミニランタイム](/ja/articles/rknn-server-proxy/)

**RKNNボードのデバッグ: 有効、点検およびリセット ログ**

[RKNN トラブルシューティング:接続、メモリ、ストレージ、権限](/ja/articles/rknn-server-troubleshooting/)

</div>

{% raw %}

## 5. .. 詳細情報 rknn_server ログ {#5-detailed-rknn_server-logs}
デフォルトでは、詳細なログが無効になっています。 プラットフォームの手順を使用して、ボード接続中にエラーを診断できるようにします。
### 5.1 Androidの {#51-android}
1. 詳細なロギングを設定し、プロキシを開始します。

```
adb logcat -c
adb shell "killall rknn_server"
adb shell "setprop persist.vendor.rknn.server.log.level 5 && nohup /vendor/bin/rknn_server >/dev/null"&
```

2. プロキシサービスが正常に開始したことを確認してください。

```
adb shell ps -ef|grep rknn_server
```

3. PC上でPythonの推論プログラムを実行します。
4. 実行時間ログを表示します。

```
adb logcat
```

5. 詳細なログは、推論を遅くします。 デフォルトロギングレベルを以下に復元します。

```sh
adb shell "killall rknn_server"
adb shell "setprop persist.vendor.rknn.server.log.level 0 && nohup /vendor/bin/rknn_server >/dev/null"&
```

### 5.2 Linux (RV1103/RV1106/RV1103Bを除く) {#52-linux-excluding-rv1103rv1106rv1103b}
1. 詳細なプロキシログのディレクトリを作成します。

```
adb shell mkdir -p /userdata
```

2. ログ環境を設定し、プロキシを詳細ロギングで起動します。

```
adb shell "killall rknn_server"
adb shell "export RKNN_SERVER_LOGLEVEL=5 && nohup /usr/bin/rknn_server >/userdata/server.log"&
```

3. プロキシサービスが正常に開始したことを確認してください。

```
adb shell ps -ef|grep rknn_server
```

`rknn_server` のプロセス ID をチェックします。 その存在は、成功したスタートアップを示しています。 ボードシェルを`adb shell`で入力し、以下のように手動でサービスを開始してください。

```
export RKNN_SERVER_LOGLEVEL=5
nohup /usr/bin/rknn_server >/userdata/server.log&
exit
```

4. PC上でPythonの推論プログラムを実行します。
5. ログを表示

```
adb shell cat /userdata/server.log
```

6. 詳細なログは、推論を遅くします。 デフォルトロギングレベルを以下に復元します。

```sh
   adb shell "killall rknn_server"
   adb shell "export RKNN_SERVER_LOGLEVEL=0 && nohup /usr/bin/rknn_server >/userdata/server.log"&
```

### 5.3 Linux (RV1103/RV1106/RV1103B) {#53-linux-rv1103rv1106rv1103b}
1. 詳細なプロキシログのディレクトリを作成します。

```
adb shell mkdir -p /userdata
```

2. ログ環境を設定し、プロキシを詳細ロギングで起動します。

```
adb shell "killall rknn_server"
adb shell "export RKNN_SERVER_LOGLEVEL=5 && nohup  /oem/usr/bin/rknn_server >/userdata/server.log"&
```

3. プロキシサービスが正常に開始したことを確認してください。

```
adb shell ps|grep rknn_server
```

`rknn_server` のプロセス ID をチェックします。 その存在は、成功したスタートアップを示しています。 ボードシェルを`adb shell`で入力し、以下のように手動でサービスを開始してください。

```
export RKNN_SERVER_LOGLEVEL=5
nohup /oem/usr/bin/rknn_server >/userdata/server.log&
exit
```

4. PC上でPythonの推論プログラムを実行します。
5. ログを表示

```
adb shell cat /userdata/server.log
```

6. 詳細なログは、推論を遅くします。 デフォルトロギングレベルを以下に復元します。

```sh
adb shell "killall rknn_server"
adb shell "export RKNN_SERVER_LOGLEVEL=0 && nohup  /oem/usr/bin/rknn_server >/userdata/server.log"&
```

{% endraw %}
