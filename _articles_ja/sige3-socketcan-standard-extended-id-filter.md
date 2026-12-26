---
title: Sige3 の candump で 123 を指定しても拡張フレームが届くのはなぜか
description: 4 個の Classic CAN フレームを使って SocketCAN のマスクを比較します。ログの変換でフレーム形式が失われていないか確認してから、RK3568 の送信側を調べます。
excerpt: 4 個の Classic CAN フレームを使って SocketCAN のマスクを比較します。ログの変換でフレーム形式が失われていないか確認してから、RK3568 の送信側を調べます。
translation_key: sige3-socketcan-standard-extended-id-filter
slug: sige3-socketcan-standard-extended-id-filter
lang: ja
date: '2026-12-26'
author: ArmSoM Editorial
category: interfaces
products:
- Sige3
tags:
- RK3568B2
- Linux
- SocketCAN
- can-utils
- CAN
image: /assets/fae-engineering-20261226/sige3-socketcan-standard-extended-id-filter-en.webp
social_image: /assets/fae-engineering-20261226/sige3-socketcan-standard-extended-id-filter-en.webp
social_image_alt: 下位 11 ビットだけを照合すると 4 件すべてが一致し、標準形式と拡張形式の厳密なフィルターには各 1 件だけが一致する。
---

`candump can0,123:7FF` に `00000923#C3` が表示されるのは、`7FF` が ID の下位 11 ビットしか比較しないためです。ID が `0x123` の標準データフレームだけを見るには `123:C00007FF` を、同じ数値の拡張データフレームには `00000123:DFFFFFFF` を指定します。送信中に形式が変わったかを調べる前に、両者を分けて記録します。

[ArmSoM Sige3](https://www.armsom.org/sige3)（RK3568B2）を例に、SocketCAN と `vcan` が使える Linux 6.1、iproute2、can-utils を想定します。ここでは Classic CAN のみを扱います。仮想インターフェースを使うので、トランシーバーの接続や実機の CAN ポートの有効化は不要です。

## 1. 違う ID が同じ測定項目に入る仕組み

ゲートウェイが標準フレーム `123#A1` を温度、拡張フレーム `00000123#B2` を装置の状態として処理するとします。CSV 出力時に ID を十進数に変換し、数値だけで集計すると両方が 291 に入ります。バス上の通信が正常でも、状態値が温度の急変に見えます。インターフェース、ID の数値、形式、RTR フラグ、データを別々の項目で保存してください。

SocketCAN の通常の一致条件は `(received_can_id & mask) == (filter_id & mask)` です。3 件目は `0x923 = 0x800 + 0x123` なので、`0x923 & 0x7FF = 0x123` が成立します。元の数値が違っても一致します。フィルターの役割は受信先の選別で、フレーム自体は変化しません。

![下位 11 ビットだけを照合すると 4 件すべてが一致し、標準形式と拡張形式の厳密なフィルターには各 1 件だけが一致する。](/assets/fae-engineering-20261226/sige3-socketcan-standard-extended-id-filter-en.webp)

*左が送信内容、各列の下がフィルターの ID です。A1 と B2 は ID の数値が同じでも形式が異なります。*

## 2. 四つの端末で同時に比較する

まず端末 4 で未使用の `vcan26` を作成します。作成に成功し、種類が `vcan`、フラグに `UP` があることを確認してから進みます。種類が不明と表示されたら `CONFIG_CAN_VCAN` と `CONFIG_CAN_RAW` を確認します。モジュール構成なら `sudo modprobe vcan` と `sudo modprobe can_raw` で読み込めます。稼働中の設備のバスで代用しないでください。

```bash
uname -r
sudo ip link add dev vcan26 type vcan &&
  sudo ip link set dev vcan26 up &&
  ip -details link show dev vcan26
```

**端末 1、2、3 に次のコマンドを 1 行ずつ分けて入力します。** 三つとも起動したままにします。`-L` はログ形式で端末に出力するので、ID 先頭のゼロを確認できます。一つのシェルにまとめて貼ると、最初のコマンドが待機したままになります。

```bash
candump -L vcan26,123:7FF
candump -L vcan26,123:C00007FF
candump -L vcan26,00000123:DFFFFFFF
```

端末 4 に戻り、次の 4 件を順に 1 回ずつ送信します。データフレームは先頭のバイトで区別できます。最後の `R1` は 1 バイトを要求するリモートフレームで、データは含みません。

```bash
cansend vcan26 '123#A1'
cansend vcan26 '00000123#B2'
cansend vcan26 '00000923#C3'
cansend vcan26 '123#R1'
```

## 3. 受信件数の予想が 4、1、1 になる理由

| 送信内容 | 受信する端末番号 |
|---|---|
| `123#A1` | 1, 2 |
| `00000123#B2` | 1, 3 |
| `00000923#C3` | 1 |
| `123#R1` | 1 |

表はマスクから計算した結果です。`CAN_EFF_FLAG`（`0x80000000`）は 29 ビットの拡張形式と 11 ビットの標準形式を区別します。`CAN_RTR_FLAG`（`0x40000000`）はリモートフレームとデータフレームを区別します。両方を合わせた `0xC0000000` と `0x7FF` または `0x1FFFFFFF` のビット単位の論理和が、端末 2 と 3 のマスクです。比較する位置はマスクで、期待値はフィルター ID で決まります。can-utils は 16 進数の 3 桁を標準、8 桁を拡張として扱うため、先頭のゼロにも意味があります。

端末 2 にリモートフレームが入ったら RTR のマスクを、端末 3 に C3 が入ったら 29 ビット全体を照合しているかを確認します。最初の端末が 4 件未満なら、すべての受信処理を同じネットワーク名前空間で起動してから再送します。終了時は Ctrl+C で止め、`sudo ip link del dev vcan26` で今回作ったデバイスだけを削除します。

## 4. RK3568 の送信側を調べる条件

仮想インターフェースの通信は基板の CAN コントローラーを通りません。実機だけで起きる場合は [Sige3 のハードウェア資料](https://docs.armsom.org/armsom-sige3) と手元の回路でコントローラー、ピンの多重化、トランシーバーを確認します。USB CAN アダプターには独自のコントローラーがあり、ホストの SoC 名だけで内蔵 CAN のエラッタを適用できません。

独立した試験環境で、一度の送信について三つの記録を照合します。送信アプリで要求直前の `can_id` と一意な連番を保存し、別の受信機で ID フィルターを付けず `candump -L can0` を実行します。最後にアプリの出力で同じ連番を探します。`can0` はそれぞれの実際のインターフェース名に置き換えます。送信側のローカルエコーだけでは受信結果は分かりません。

```bash
ip -details -statistics link show dev can0
ethtool -i can0
ethtool -S can0
```

送信側で試験前後の表示を比較します。上流の `rockchip_canfd` ドライバーには `tx_extended_as_standard_errors` という統計項目があります。リセットなしで 7 から 9 に増えたら、検出が 2 回増えたことを示します。受信アプリの欠落数までは分かりません。BSP に項目がなければ取得不可として記録します。

受信機の生ログが拡張形式で、出力時に `123` しか残らない場合は出力処理を見直します。送信要求が拡張形式で、別の受信機が同じ連番を標準形式で記録した場合に、チップのリビジョン、使用中のドライバー、エラッタ第 6 項の適用範囲を照合します。両端の生ログを保存し、経路上のゲートウェイによるフレーム形式の変換も調べます。機種名や広いフィルターの結果だけでは原因を決められません。

## 5. 参考資料と関連手順

- Rockchip, *RK3568 CAN Errata Notice*, IC-EN-001, V2.0 (2023-08-26)、1–2、4、11 ページの第 6 項を参照。表紙の表記は Ver1.0 で、版と日付は 2 ページの改訂履歴に従いました。[公開メーリングリスト](https://lists.infradead.org/pipermail/linux-rockchip/2024-September/050807.html)と[ドライバーの統計](https://github.com/torvalds/linux/blob/master/drivers/net/can/rockchip/rockchip_canfd-ethtool.c)も参照してください。
- [SocketCAN の照合規則](https://docs.kernel.org/networking/can.html)と [can-utils](https://github.com/linux-can/can-utils)。
- [Rockchip CAN の設定](/ja/articles/031-rockchip-can/) · [ローカルエコーと相手側の受信](/ja/articles/socketcan-local-echo-peer-reception/) · [RK3568 の制御インターフェース](/ja/articles/rk3568-audio-control-interfaces-hardware/)
