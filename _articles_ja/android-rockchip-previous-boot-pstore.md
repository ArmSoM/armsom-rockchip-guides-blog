---
title: Rockchip Android の再起動後に前回の kernel panic ログを探す
description: 不定期な再起動では、pstore の記録と新しい起動のログを別々に保存します。
excerpt: 不定期な再起動では、pstore の記録と新しい起動のログを別々に保存します。
translation_key: android-rockchip-previous-boot-pstore
slug: android-rockchip-previous-boot-pstore
lang: ja
date: '2026-12-08'
author: ArmSoM Editorial
category: android
products: []
tags:
- Android
- ramoops
- pstore
image: /assets/engineering-notes-c-20261208/android-rockchip-previous-boot-pstore-en.webp
social_image: /assets/engineering-notes-c-20261208/android-rockchip-previous-boot-pstore-en.webp
social_image_alt: 前回のクラッシュ記録と現在のカーネルログを別の起動区間として示した図
---

## まず残っているファイルを保存する

アクセスが認められたデバッグ端末で、再起動直後に /sys/fs/pstore を調べます。ramoops が設定されていれば dmesg-ramoops-N やコンソールの記録が残る場合があります。元の名前、ビルド識別子、採取時刻を添えてコピーします。N は記録スロットで、起動回数を示しません。

## 二つの起動の順序を整理する

現在の dmesg は通常、今のカーネルの起動から始まります。保存ログで最初の異常、スタック、末尾数行を取り出し、リセット理由やシリアル記録と照合します。最後に出力したドライバーが原因とは限りません。起動からの相対時刻は起動ごとに比較します。

```bash
adb shell getprop ro.build.fingerprint
adb shell getprop ro.boot.bootreason
adb shell ls -la /sys/fs/pstore
adb pull /sys/fs/pstore ./pstore-capture
```

![前回のクラッシュ記録と現在のカーネルログを別の起動区間として示した図](/assets/engineering-notes-c-20261208/android-rockchip-previous-boot-pstore-en.webp)

## 空のディレクトリーを解釈する

カーネル設定、予約メモリー、ログ回収サービス、読み取り権限を確認します。完全な電源断で RAM の内容が失われることもあります。記録がなければその旨を書き、外部コンソールの記録があれば併せて保管します。

コンソール記録しか残っていない場合は、最後の完全な行と途切れた位置を記録します。電源断やウォッチドッグによるリセットでもログは突然途切れるので、別途取得したリセット要因と照合します。

## 技術資料と関連記事

- [Linux · Ramoops oops/panic logger](https://docs.kernel.org/admin-guide/ramoops.html)
- [RockchipのAndroidログシステム:例外、カーネルパニックおよびログ管理](/ja/articles/258-rockchip-android-log-system/)
