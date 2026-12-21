---
title: USB ドライブ接続時に再起動する Raspberry Pi 5 の電源とケースを切り分ける
description: 無負荷状態では安定しているデバイスでも、機械式ハードディスクが起動したり、SSD が連続書き込みを開始したりすると、落下する可能性があります。
excerpt: 無負荷状態では安定しているデバイスでも、機械式ハードディスクが起動したり、SSD が連続書き込みを開始したりすると、落下する可能性があります。 Raspberry Pi 5 と Sige7 の電源要件はそれぞれマニュアルで確認する必要があり、デバッグ中に同じ一連の制御実験を使用できます。まず、マシンの再起動、USB バスのリセット、ファイル システムのエラーを区別します。
translation_key: pi5-usb-ssd-power-transients
slug: pi5-usb-ssd-power-transients
lang: ja
date: '2026-12-03'
author: ArmSoM
category: power
products:
- Sige7
tags:
- Raspberry Pi
- Sige7
- RK3588
image: /assets/rk3588/sige7.webp
---

Raspberry Pi 5 と Sige7 の電源要件はそれぞれマニュアルで確認する必要があり、デバッグ中に同じ一連の制御実験を使用できます。まず、マシンの再起動、USB バスのリセット、ファイル システムのエラーを区別します。

## 故障時刻を同じ行に入れます

電源投入時間、ハードディスクの出現時間、最初の書き込み時間を記録し、journalctl -k -b を使用して切断または再列挙を検出します。システムが実際に再起動された場合は、以前の起動ログを調べて、ログが保持されているかどうかを確認します。デスクトップアイコンが消えただけでは、どの層が中断されているかを判断することはできません。

## 一度に 1 つの条件のみを変更します

元のディスクとブリッジ ボックスを保管し、最初にボード カードの要件を満たす電源または短いワイヤを交換してから、通常の独立した電源のハードディスク ボックスをクロステストに使用します。テスト ファイルはバックアップとともに一時ディレクトリに書き込まれます。特定のハード ドライブ ボックスのみが再表示される場合は、ブリッジ チップ、ケーブル、および実際にネゴシエートされた速度を確認してください。

## 合格方法

元のワークロードを使用してコールド スタートからホット安定化まで実行し、リセットとデータ検証の差異が発生するかどうかを継続的に観察します。承認された電源、ケーブル長、ハードドライブエンクロージャモデル、ディスクモデルをアーカイブして、次回購入時にその組み合わせを再現できるようにします。

## ディスクを落とすときは、まず 3 種類の証拠を区別してください

| 現象 | まず確認してください | 対照実験 |
| --- | --- | --- |
| マシン起動時間のリセット | 電源供給と再起動のログ | ブリッジボックスはそのままにして、電源とワイヤーのみを交換します |
| USB デバイスのみの再列挙 | バスとハードディスクボックス | ポートまたは電源モードの変更 |
| デバイスは常にオンラインですが、読み取りと書き込みに失敗します | メディアとファイル システム | バックアップ後にデータとディスクの健全性を確認する |

## ボードの技術資料

![ArmSoM Sige7](/assets/rk3588/sige7.webp)

- [ArmSoM Sige7 · ハードウェアとインターフェースの手引き](https://docs.armsom.org/ja/armsom-sige7) · [Sige7 · 製品ページ](https://www.armsom.org/sige7)
- [Raspberry Pi 5 製品仕様](https://www.raspberrypi.com/products/raspberry-pi-5/)
- [Raspberry Pi ハードウェアと GPIO のドキュメント](https://www.raspberrypi.com/documentation/computers/raspberry-pi.html)
- [Raspberry Pi公式電源ドキュメントソースファイル](https://github.com/raspberrypi/documentation/blob/master/documentation/asciidoc/computers/raspberry-pi/power-supplies.adoc)

## 関連する記事

- [高出力 USB-C 充電器でも Orange Pi が電力不足になる理由](/ja/articles/orange-pi-type-c-power-budget/)
- [NanoPi NAS の USB ドライブが外れるとシステムディスクが埋まる理由](/ja/articles/nanopi-usb-nas-missing-mount/)
