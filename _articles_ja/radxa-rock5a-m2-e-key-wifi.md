---
title: Radxa ROCK 5A に合う M.2 E Key 無線モジュールの選び方
description: コネクタを差し込むだけで、見た目とキーの位置の問題だけが解決されます。
excerpt: コネクタを差し込むだけで、見た目とキーの位置の問題だけが解決されます。 ROCK 5A ワイヤレス拡張を選択する場合は、実際にスロットに配置されているバス、モジュール ドライバー、アンテナ、シャーシの固定ポイントも確認する必要があります。 ArmSoM の拡張機能を選択する場合も同じ調達アプローチが適用されますが、スロット機能は個別に検証する必要があります。
translation_key: radxa-rock5a-m2-e-key-wifi
slug: radxa-rock5a-m2-e-key-wifi
lang: ja
date: '2026-12-03'
author: ArmSoM
category: connectivity
products:
- Sige5
tags:
- Radxa
- Sige5
- RK3576
image: /assets/rk3576/sige5.webp
---

ROCK 5A ワイヤレス拡張を選択する場合は、実際にスロットに配置されているバス、モジュール ドライバー、アンテナ、シャーシの固定ポイントも確認する必要があります。 ArmSoM の拡張機能を選択する場合も同じ調達アプローチが適用されますが、スロット機能は個別に検証する必要があります。

## Wi-Fi と Bluetooth を逆アセンブルする

コンビネーション カードの 2 つの機能は、異なるバスを使用する場合があります。マザーボードのインターフェイスの説明とモジュールのデータシートを比較して、Wi-Fi と Bluetooth にそれぞれ必要な接続を書き留めます。ワイヤレス ネットワークは利用できても Bluetooth が表示されない場合は、カード全体の破損が問題の原因ではなく、まず Bluetooth に対応するバスとファームウェアを確認してください。

## 列挙情報を使用して商品を検査する

電源を入れた後、PCIe と USB のデバイス リストをそれぞれ確認し、カーネルによって要求されたデバイス ID、バインドされたドライバー、およびファームウェア名を記録します。列挙できてもインターネットに接続できない場合は、無線周波数設定、アンテナ、ネットワーク構成を確認してください。バスの列挙とネットワーク テストは別々に実行してください。

## 最終使用環境に応じた調達

デバイスがバーコードをスキャンする Bluetooth 周辺機器を必要とする場合、デバイスは実際にペアリングを完了し、Wi-Fi を動作させながら送信を 1 回続けます。無線スループットテストを組み合わせてのみ、両方の機能がマシン全体で使用できることを証明することはできません。

## PCIe および USB サブ機能をそれぞれインベントリ

~~~sh
lspci -nnk
lsusb -t
rfkill list
~~~

## ボードの技術資料

![ArmSoM Sige5](/assets/rk3576/sige5.webp)

- [ArmSoM Sige5 · ハードウェアとインターフェースの手引き](https://docs.armsom.org/ja/armsom-sige5) · [Sige5 · 製品ページ](https://www.armsom.org/sige5)
- [Radxa ROCK 5A の PCIe E Key インターフェイス](https://docs.radxa.com/en/rock5/rock5a/getting-started/interface-usage/pcie-e-key)
- [Linux カーネル USB ドキュメント](https://docs.kernel.org/driver-api/usb/index.html)

## 関連する記事

- [Radxa で PCIe ネットワークカードが lspci に出てもインターフェースがないとき](/ja/articles/radxa-pcie-enumerates-no-interface/)
- [金属ケースに入れると Orange Pi 5B の Wi-Fi が切れるときのアンテナ検証](/ja/articles/orange-pi-5b-wifi-cabinet-antenna/)
