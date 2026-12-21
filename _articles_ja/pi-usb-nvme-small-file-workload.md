---
title: Raspberry Pi で USB SSD から NVMe に替えるとビルドはどれだけ速くなるか
description: インクリメンタルコンパイルがどれくらい高速になるかを答えることができるシーケンシャル読み取り帯域幅はありません。
excerpt: インクリメンタルコンパイルがどれくらい高速になるかを答えることができるシーケンシャル読み取り帯域幅はありません。プロジェクト ディレクトリには、多くの場合、多数の短いファイル、メタデータ操作、およびリンク ステージが含まれます。 Raspberry Pi 5 拡張ストレージと Sige7 の NVMe 構成を比較する場合は、テスト チームが毎日実際に待っているタスクに優先順位を付けます。
translation_key: pi-usb-nvme-small-file-workload
slug: pi-usb-nvme-small-file-workload
lang: ja
date: '2026-12-03'
author: ArmSoM
category: storage
products:
- Sige7
tags:
- Raspberry Pi
- Sige7
- RK3588
image: /assets/rk3588/sige7.webp
---

プロジェクト ディレクトリには、多くの場合、多数の短いファイル、メタデータ操作、およびリンク ステージが含まれます。 Raspberry Pi 5 拡張ストレージと Sige7 の NVMe 構成を比較する場合は、テスト チームが毎日実際に待っているタスクに優先順位を付けます。

## 繰り返し可能な作業ディレクトリを準備する

同じソースコード、ツールチェーン、並列処理を修正し、ソースファイルを配置して製品を特定のディスクに構築します。使用可能なメモリを記録しながら、ファイル変更後の最初の完全ビルドと増分ビルドの時間を別々に計測します。ボード間で比較する場合、CPU の違いも全体のスコアに考慮されます。

## キャッシュとメディアを区別する

2 番目の連続したビルドは、ページ キャッシュとビルド キャッシュの影響を受けます。ブート後の最初のタスクを表すにはコールド ブート サンプルの別個のセットを使用し、毎日の編集を表すにはホット サンプルのセットを使用します。 2 回目には数秒しかかからない場合は、同じファイルのバッチが実際に再コンパイルされたかどうかを確認してください。

## 結果を開発時間に変える

たとえば、毎日 1 つの完全なビルドと 40 の増分ビルドのみが実行され、2 つの項目の累積待機はそれぞれの頻度に従って計算される必要があります。失敗した再試行とともに温度をログに記録することで、より高価なストレージが開発者固有の問題を解決できるかどうかを説明できます。

## ボードの技術資料

![ArmSoM Sige7](/assets/rk3588/sige7.webp)

- [ArmSoM Sige7 · ハードウェアとインターフェースの手引き](https://docs.armsom.org/ja/armsom-sige7) · [Sige7 · 製品ページ](https://www.armsom.org/sige7)
- [Raspberry Pi 5 製品仕様](https://www.raspberrypi.com/products/raspberry-pi-5/)
- [ユーザー事例：Sige7 で構築するモジュール式ポータブル NAS「ArmSoMNAS」](https://blog.armsom.org/ja/articles/armsomnas-sige7-portable-nas/)

## 関連する記事

- [Orange Pi NAS で写真一覧だけ遅いとき Sige7 への移行前に測ること](/ja/articles/orange-pi-smb-fast-big-slow-small/)
- [Radxa ROCK 5 のローカル DB で SSD の速度低下と SoC のクロック制限を切り分ける](/ja/articles/radxa-rock5-nvme-thermal-placement/)
