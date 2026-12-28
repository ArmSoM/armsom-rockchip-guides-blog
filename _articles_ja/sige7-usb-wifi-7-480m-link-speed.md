---
title: Sige7 に USB 接続の Wi-Fi 7 子機を挿しても lsusb が 480M と表示するのはなぜ？
description: ArmSoM Sige7 の無線インターフェースから USB デバイスを特定し、USB の接続速度、Wi-Fi の送信レート、TCP の実効速度を切り分けます。
excerpt: ArmSoM Sige7 の無線インターフェースから USB デバイスを特定し、USB の接続速度、Wi-Fi の送信レート、TCP の実効速度を切り分けます。
translation_key: sige7-usb-wifi-7-480m-link-speed
slug: sige7-usb-wifi-7-480m-link-speed
lang: ja
date: '2026-12-28'
author: ArmSoM Editorial
category: interfaces
products:
- Sige7
tags:
- RK3588
- Linux
- Wi-Fi 7
- USB 3.0
- lsusb
- iperf3
image: /assets/fae-engineering-20261228/sige7-usb-wifi-7-480m-link-speed-en.webp
social_image: /assets/fae-engineering-20261228/sige7-usb-wifi-7-480m-link-speed-en.webp
social_image_alt: wlan1 から USB インターフェース 1-2:1.0 を経てデバイス 1-2 にたどり着き、480M と 5000M を見分ける例。
---

**まず `480M` がどの機器の行に表示されているか確認しましょう。** 外付け Wi-Fi 子機の行なら、現在の接続は USB High-Speed で、物理層の速度は 480 Mbit/s です。無線側が Wi-Fi 7 でつながっていても、この USB 区間を通る片方向の TCP 通信で 1 Gbit/s には届きません。別の Bluetooth デバイスの行を見ている場合は、子機の速度はまだ分かりません。

ここでは [ArmSoM Sige7](https://www.armsom.org/sige7)（RK3588）と Linux 6.1 を例にします。外付け子機にはカーネルに対応したドライバーとファームウェアが必要です。数値は仕様値と計算例です。スクリプトは模擬デバイスディレクトリで確認しました。今回、Sige7 で各モジュールの転送速度は測定していません。

## 無線モジュールの接続バスを確認する

[Sige7 のハードウェア資料](https://docs.armsom.org/armsom-sige7)に記載されている内蔵モジュールは Wi-Fi 6 対応の AP6275P です。USB 子機を追加すると無線インターフェースが 2 つになる場合があります。`wlan0` と `wlan1` の番号だけでは外付け子機を特定できません。

Rockchip の一覧にはホスト側の接続方法が異なる 2 種類の Wi-Fi 7 モジュールが載っています。最大速度を比べる前に、バスとサポート範囲を確認します。

| 型番 | バス | 区分 |
|---|---|---|
| AP6684P | PCIe | SS |
| MWH701S | USB 3.0 | DS |

1 ページの SYN4384 / AP6684P は最大 1200 Mbit/s で、SS は SDK でのサポートを示します。2 ページの MT7925AUN / MWH701S は最大 1785 Mbit/s で、DS はデータシート上の対応を示します。いずれも一覧にある無線側の速度です。DS だけでは、利用中の Linux イメージに動作するドライバーがあるか判断できません。どちらの記載も Sige7 でのモジュール交換を保証するものではありません。

## 無線インターフェースから USB デバイスをたどる

`usbutils`、`iw`、`iproute2`、Python 3、`iperf3` を用意します。子機を挿す前後でデバイス一覧を比較します。Wi-Fi 経由で遠隔操作している場合は先にシリアルコンソールか別の管理回線に切り替えてください。

```bash
uname -r
iw dev
ip -br link
lsusb
lsusb -t
```

[lsusb のツリー表示](https://man7.org/linux/man-pages/man8/lsusb.8.html)で `root_hub` はルートハブを示します。そこに `5000M` と出ても、子機の行を別に確認します。USB 機器が増えたのに無線インターフェースが増えないときは、機器 ID、ドライバーの割り当て、ファームウェアの読み込みログを調べます。[Linux の Wi-Fi と Bluetooth の移植手順](/ja/articles/208-rockchip-linux-wifi-bt/)も参照してください。この段階で内蔵 Wi-Fi を測ると別の機器の結果になります。

次のコードを `usb_link.py` として保存します。ネットワークインターフェースの `device` リンクから上にたどり、上流ハブに到達する前に最初の USB デバイスで止まります。[Linux 6.1 の USB sysfs 仕様](https://github.com/torvalds/linux/blob/v6.1/Documentation/ABI/stable/sysfs-bus-usb)では `speed` の単位は Mbit/s です。

```python
import sys
from pathlib import Path

if len(sys.argv) != 2 or "/" in sys.argv[1]:
    sys.exit("Usage: python3 usb_link.py wlan1")
link = Path("/sys/class/net") / sys.argv[1] / "device"
try:
    start = link.resolve(strict=True)
    for node in (start, *start.parents):
        if not (node / "idVendor").is_file():
            continue
        if "DEVTYPE=usb_device" not in (node / "uevent").read_text().splitlines():
            continue
        def get(key):
            return (node / key).read_text().strip()
        print("netdev", sys.argv[1], "path", start)
        print("USB", node.name, "bus", get("busnum"), "dev", get("devnum"))
        print("ID", get("idVendor") + ":" + get("idProduct"))
        print("speed", get("speed"), "Mbit/s")
        break
    else:
        sys.exit("No USB device found in this interface path")
except OSError as exc:
    sys.exit(str(exc))
```

`wlan1` を実際の名前に置き換えます。出力されたバス番号、デバイス番号、ベンダー ID と製品 ID を `lsusb` と照合します。抜き挿しでデバイス番号が変わることがあります。

```bash
nic=wlan1
python3 usb_link.py "$nic"
iw dev "$nic" link
ip -4 -br addr show dev "$nic"
```

![wlan1 から USB インターフェース 1-2:1.0 を経てデバイス 1-2 にたどり着き、480M と 5000M を見分ける例。](/assets/fae-engineering-20261228/sige7-usb-wifi-7-480m-link-speed-en.webp)

*名前と経路は一例です。無線インターフェースから上にたどり、最初に見つかる USB デバイスで速度を読みます。下段は接続条件によって変わる 2 通りの結果です。*

USB デバイスが見つからない場合は、内蔵または仮想インターフェースを選んでいないか確認します。`iw` が未接続を示していても、USB 速度は取得できます。実効速度を測る前にはアクセスポイントに接続してください。

## 直接接続で 480M の原因を切り分ける

Sige7 には USB 3.0 と USB 2.0 のホストポートが 1 つずつあります。[RK3588 の USB 接続資料](/ja/articles/169-rockchip-rk3588-usb/)で経路を確認します。最初の 2 回は同じ子機を使い、挿し替えるたびに機器を確認します。

1. 元の構成で `speed` と経由するハブを記録します。`480M` を 10 進表記で換算すると `480 / 8 = 60 MB/s` です。プロトコルのオーバーヘッドを引く前の値です。
2. ドック、変換アダプター、延長ケーブルを外し、USB 3.0 ホストに直接挿します。`5000M` なら同じ換算で `625 MB/s` です。部品を一つずつ戻し、どの時点で速度が落ちるか調べます。
3. 直結でも `480M` なら、5 Gbit/s で動作することを確認済みの機器で同じポートを試し、子機を別のホストでも試します。子機の製品基板で SuperSpeed の信号線が配線されているか、ドライバーや機器のモードで速度が制限されていないか確認します。

## 測定時のパケットが外付け子機を通るか確かめる

[iw の説明](https://wireless.docs.kernel.org/en/latest/en/users/documentation/iw.html)にある `tx bitrate` は直近の無線送信レートです。電波強度、チャネル幅、変調方式によって変わります。LAN 内で有線接続した端末で `iperf3 -s` を起動します。次の例のアドレスを順に、子機の IPv4 アドレスとサーバーのアドレスに置き換えます。

```bash
src=192.0.2.20
peer=192.0.2.10
ip -4 route get "$peer" from "$src"
# Check the route and interface before running the next lines.
iperf3 -c "$peer" -B "$src" -t 20
iperf3 -c "$peer" -B "$src" -t 20 -R
```

まず経路の照会だけを実行します。`dev` が調べた無線インターフェースと一致することを確認してください。有線 LAN、内蔵 Wi-Fi、VPN を通る場合は先に経路を見直します。[iperf3 のオプション](https://software.es.net/iperf/invoking.html)で `-B` は送信元アドレスを指定します。通常は Sige7 からサーバーに送り、`-R` で逆方向に送ります。両方とも受信側の平均値を比較します。

## 結果から次に調べる場所を決める

**USB が 5000M でも TCP が遅い場合。** 設置場所とアクセスポイントを固定し、信号強度、無線レート、サーバー側の有線リンク、CPU 負荷を確認します。1 Gbit/s を超える速度が目標なら、アクセスポイントとサーバー間のギガビットポートも上限になります。[USB の性能調査手順](/ja/articles/159-rockchip-usb-performance/)も役立ちます。

**USB が 480M のまま測定値が 480 Mbit/s を超えた場合。** デバイス番号、経路、単位を再確認します。同じ USB 2.0 区間を通る片方向の TCP ペイロードは物理層の速度を超えません。

インターフェース名、機器 ID、USB 速度、アクセスポイント、双方向の TCP 結果を 1 行に記録しておきます。ハブ交換やイメージ更新後に、どの値が変化したか追跡できます。

参考資料は *Rockchip Wi-Fi BT Situation*, Ver2.2 (2026-07-09)、1–2 ページです。1 ページに区分の説明と AP6684P、2 ページに MWH701S が記載されています。
