---
title: RKNNのトラブルシューティング:接続、メモリ、ストレージ、権限
description: RKNNのトラブルシューティング:接続、メモリ、ストレージ、権限
excerpt: RKNNのトラブルシューティング:接続、メモリ、ストレージ、権限
translation_key: rknn-server-troubleshooting
slug: rknn-server-troubleshooting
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

板ダバッギングシリーズ・3/3

[RKNNボードプロキシ:セットアップ、デプロイメント、ミニランタイム](/ja/articles/rknn-server-proxy/)

[RKNNボードのデバッグ: 有効化、検査、リセットログ](/ja/articles/rknn-server-logging/)

**RKNNのトラブルシューティング:接続、メモリ、ストレージおよび権限**

</div>

{% raw %}

## 6. .. よくある質問 {#6-faq}
### 課題1 {#issue-1}
Debian では、rknn_server は既にバックグラウンドで実行されていますが、ボードの推論はまだレポートします。

```
D NPUTransfer: ERROR: socket read fd = 4, n = -1: Connection reset by peer
D NPUTransfer: Transfer client closed, fd = 4
E RKNNAPI: rknn_init,  server connect fail!  ret = -9(ERROR_PIPE)!
E build_graph: The rknn_server on the concected device is abnormal, please start the rknn_server on the device according to:
               https://github.com/airockchip/rknn-toolkit2/blob/master/doc/rknn_server_proxy.md
```

**ソースのソリューション:** これは通常、Debianファームウェアのアデブドがポート5037で聴くことができないためです。 ボードにチェックを入れる:

```
netstat -n -t -u -a
```

ポート5037が不在の場合、次のコマンドを使用してadbdをダウンロードして更新し、ボードを再起動します。 それ以外の場合は、これらの手順をスキップします。

```
wget -O adbd.zip https://ftzr.zbox.filez.com/v2/delivery/data/7f0ac30dfa474892841fcb2cd29ad924/adbd.zip
unzip adbd.zip
adb push adbd/linux-aarch64/adbd /usr/bin/adbd
```

デバイスシェルを使用して、Adbd に実行権限を追加します。

```sh
adb shell "chmod +x /usr/bin/adbd"
adb reboot
```

再起動後、起動手順を使用してrknn_serverを起動し、再びボードの推論を試してください。
### 課題2 {#issue-2}
RV1103/RV1106/RV1103B では、エラーは `E RKNN: failed to allocate fd, ret: -1, errno: 12` または OOM です。
**ソリューション:** デバイス上でRkLunch-stop.shを実行し、メモリを使用して他のアプリケーションを停止し、ボードの侵入を試みる前にrknn_serverを>=2.1.0にアップグレードします。
### 課題3 {#issue-3}
RV1103/RV1106/RV1103B の Python init_runtime インターフェイスは、レイヤーのタイミングを付与しません。
理由: これらのプラットフォーム ** はサポートしていません** perf_debug = True.
### 課題4 {#issue-4}
RV1103/RV1106/RV1103Bでは、利用可能なボードストレージのモデルが大きすぎるため、accuracy_analysisは失敗します。
**ソリューション:** df -h でデバイス上のストレージを検査します。 出力例:

```sh
Filesystem                Size      Used Available Use% Mounted on
ubi0:rootfs              17.0M     14.1M      2.9M  83% /
devtmpfs                 27.4M         0     27.4M   0% /dev
tmpfs                    27.5M         0     27.5M   0% /dev/shm
tmpfs                    27.5M      8.0K     27.5M   0% /tmp
tmpfs                    27.5M     84.0K     27.4M   0% /run
/dev/ubi5_0              20.6M     14.5M      6.1M  70% /oem
/dev/ubi6_0              52.8M     24.5M     28.2M  46% /userdata

```

この例では、/userdata/ は最も空きスペースが最も多くあります。 中間の精度解析ファイルで使用し、rknn_serverを再起動します。 PC上で実行:

```
adb shell "killall rknn_server"
adb shell "export RKNN_DUMP_DIR=/userdata/dumps && nohup /usr/bin/rknn_server >/dev/null"&
```

RV1103/RV1106/RV1103Bでは、中間結果はデフォルトで/tmp/dumpに保存されます。 デフォルトを復元するには、次のコマンドを実行します。

```
adb shell "killall rknn_server"
adb shell "unset RKNN_DUMP_DIR && nohup /usr/bin/rknn_server >/dev/null"&
```

デバイスストレージが不足しているとRV1103/RV1106/RV1103Bファームウェアは、NFSマウントをサポートし、精度解析前にダンプディレクトリをNFSにマウントします。 サーバIP 192.168.1.1 とサーバディレクトリ /data0/nfs_shared を想定し、デバイス上で実行して /userdata/dumps にマウントします。

```
# 以241为例
mkdir -p /userdata/dumps
mount -t nfs -o nolock 192.168.1.1:/data0/nfs_shared /userdata/dumps
```

### 発行 5 {#issue-5}
adb で Runtime ライブラリをUpdating は効果がありません。
**ソリューション:** ライブラリを更新した後、rknn_serverを再起動します。次のボードの推論は、更新を使用します。 RV1103/RV1106/RV1103B では、librknnmrt.so が /oem/usr/lib にあることを保証します。 同じ名前のライブラリが /usr/lib/ に存在する場合、ソースは /usr/lib/librknnmrt.so を削除し、 rknn_server を再起動します。
### 発行 6 {#issue-6}
プロキシサービスは、Android上で起動したときに許可の問題が発生します。
**ソースのソリューション:** `adb shell setenforce 0` を使用して SELinux の執行を無効にします。

{% endraw %}
