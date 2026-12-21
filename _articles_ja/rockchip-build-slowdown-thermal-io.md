---
title: Rockchip のビルドが次第に遅くなる原因を温度・メモリ・ストレージで切り分ける
description: 最初のコンパイルは高速ですが、30 分後には速度が低下します。
excerpt: 最初のコンパイルは高速ですが、30 分後には速度が低下します。これは、ラジエーターが小さすぎると直接判断するには十分ではありません。メモリ負荷、スワッピング、ストレージ キューによっても、同じタスクが拡張される可能性があります。速度の変化を温度、周波数、または待ち時間にマッピングできるように、メトリクスを経時的に記録する必要があります。
translation_key: rockchip-build-slowdown-thermal-io
slug: rockchip-build-slowdown-thermal-io
lang: ja
date: '2026-12-03'
author: ArmSoM
category: system
products:
- Sige7
tags:
- Rockchip
- Sige7
- RK3588
image: /assets/rk3588/sige7.webp
---

これは、ラジエーターが小さすぎると直接判断するには十分ではありません。メモリ負荷、スワッピング、ストレージ キューによっても、同じタスクが拡張される可能性があります。速度の変化を温度、周波数、または待ち時間にマッピングできるように、メトリクスを経時的に記録する必要があります。

## 同じワークスペースで再実行します

コード バージョン、ツール チェーン、同時実行性、およびビルド ターゲットを修正し、完全ビルドと増分ビルドを区別しました。サーマル ゾーンのタイプと温度、CPU 周波数、利用可能なメモリ、および I/O 待機をタイムラインに沿って収集します。 vmstat 1 のトレンドを監視し、取引所に注目してください。

## 現象に応じて変数を変更する

温度上昇と周波数低下が同時に発生した場合は、エアダクトを改善して再度稼働させることができます。周波数が安定していて交換が明らかな場合は、まず同時実行数を減らします。 CPU がアイドル状態になることが多く、ディスク キューが長すぎる場合は、ストレージを見直してください。 1 つの項目を変更するだけでも、違いがどこから来るのかを説明できます。

## 短距離走と長距離走を分けて掲載

コールド スタートの最初のラウンドと熱安定後の複数ラウンドの時間をそれぞれレポートし、周囲温度、シャーシ、電源、並列タスクの数を示します。 1 日中実行されるコンパイル ノードの場合、調達では定常状態で 1 時間あたりに完了するビルドの数がより重要になります。

## ロード中の CPU、待機、ホット ゾーンのタイプを表示する

~~~sh
vmstat 1 5
cat /sys/class/thermal/thermal_zone*/type
cat /sys/class/thermal/thermal_zone*/temp
~~~

## ボードの技術資料

![ArmSoM Sige7](/assets/rk3588/sige7.webp)

- [ArmSoM Sige7 · ハードウェアとインターフェースの手引き](https://docs.armsom.org/ja/armsom-sige7) · [Sige7 · 製品ページ](https://www.armsom.org/sige7)
- [Linux カーネル温度制御インターフェイス](https://docs.kernel.org/driver-api/thermal/sysfs-api.html)
- [Linux カーネル I/O 統計フィールド](https://docs.kernel.org/admin-guide/iostats.html)

## 関連する記事

- [Radxa ROCK 5 のローカル DB で SSD の速度低下と SoC のクロック制限を切り分ける](/ja/articles/radxa-rock5-nvme-thermal-placement/)
- [ファンレス FriendlyELEC ゲートウェイを制御盤内で熱試験する](/ja/articles/nanopi-fanless-cabinet-derating/)
