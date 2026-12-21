---
title: Sige7 の 2 つの LAN ポートの片方だけから UDP を送信するには
description: SSH の管理接続を維持しながら、Linux の SO_BINDTODEVICE で UDP の送信先インターフェースを固定します。両ポートのキャプチャと受信側の記録を照合します。
excerpt: SSH の管理接続を維持しながら、Linux の SO_BINDTODEVICE で UDP の送信先インターフェースを固定します。両ポートのキャプチャと受信側の記録を照合します。
translation_key: sige7-linux-udp-bind-to-device
slug: sige7-linux-udp-bind-to-device
lang: ja
date: '2026-12-21'
author: ArmSoM Editorial
category: interfaces
products:
- Sige7
tags:
- RK3588
- Ethernet
- Linux
- UDP
- SO_BINDTODEVICE
image: /assets/fae-engineering-20261221/sige7-linux-udp-bind-to-device-en.webp
social_image: /assets/fae-engineering-20261221/sige7-linux-udp-bind-to-device-en.webp
social_image_alt: Sige7 の eth0 は SSH 管理用。eth1 に固定した UDP ソケットは 192.0.2.10 から 192.0.2.20 のポート 5005 に送信する。
---

Linux の UDP ソケットに **`SO_BINDTODEVICE`** を設定し、続いてデータ用インターフェースのローカル IPv4 アドレスにバインドします。どちらかが失敗したら送信を中止します。これで管理用のデフォルトルートと SSH 接続を維持したまま、対象プログラムの送信に使うポートを限定できます。

## インターフェース名と実際の配線を照合する

RK3588 搭載の [ArmSoM Sige7](https://www.armsom.org/sige7) には 2.5GbE ポートが 2 つあります。一方を管理ネットワークに、もう一方をデータ収集用 PC に直結します。SSH はつながり、送信プログラムはバイト数を表示しているのに、PC には何も届かない場合を考えます。カーネルが選ぶ経路、実際にパケットが出たポート、受信プロセスが読み取った内容を順に確認します。

![Sige7 の eth0 は SSH 管理用。eth1 に固定した UDP ソケットは 192.0.2.10 から 192.0.2.20 のポート 5005 に送信する。](/assets/fae-engineering-20261221/sige7-linux-udp-bind-to-device-en.webp)

*独立した試験ネットワークでの構成例です。コネクターの左右だけでインターフェース名を判断せず、実機で対応を確認してください。*

Linux、iproute2、tcpdump、該当するソケットオプションが使える Python 3.8 以降を用意します。ここでは管理用を `eth0` とし、データ用の `eth1` に `192.0.2.10/24`、受信 PC に `192.0.2.20/24` が設定済みとします。環境に合わせて名前とアドレスを読み替えてください。まずボード上でリンク状態とアドレスを確認します。リモート作業中は管理用ケーブルを抜かないでください。

```bash
ip -br link
ip -br -4 addr
ip route get 192.0.2.20
ip route get 192.0.2.20 from 192.0.2.10 oif eth1
```

最初の経路検索は通常選ばれる経路を示します。次の検索では送信元アドレスと出力インターフェースを指定します。`dev eth1` が表示されるか確認します。経路が見つからなければ、アドレス、プレフィックス長、ルーティングルールを確認します。ソケットをバインドしても経路は追加されません。現時点で結果が同じでも、バインドしておけば後で経路が変わったときに管理用ポートへ意図せず切り替わるのを防げます。

## 受信側を起動して両ポートを観測する

受信 PC で次のコードを実行します。データグラムを 1 件だけ、最大 30 秒待ちます。先にボード側の端末を開いておき、タイムアウトした場合は受信側を再起動します。

```bash
python3 - <<'PY'
import socket

with socket.socket(socket.AF_INET, socket.SOCK_DGRAM) as rx:
    rx.bind(("192.0.2.20", 5005))
    rx.settimeout(30)
    data, peer = rx.recvfrom(2048)
    print(peer, data)
PY
```

Sige7 で端末を 2 つ使い、次のコマンドを 1 行ずつ別々に実行します。指定の宛先アドレスとポートに向かう UDP パケットだけを記録します。試験後は両方とも `Ctrl+C` で終了します。

```bash
sudo tcpdump -nni eth0 'udp and dst host 192.0.2.20 and dst port 5005'
sudo tcpdump -nni eth1 'udp and dst host 192.0.2.20 and dst port 5005'
```

## バインドに失敗したら処理を止める

ボード上で次のコードを `send.py` として保存します。デバイスの指定には末尾にヌルバイトを付けたインターフェース名を渡します。別途 `bind()` でローカルアドレスを選び、ポートに 0 を指定して一時的な送信元ポートをカーネルに割り当てさせます。送信元 IP アドレスだけでは出力先のインターフェースを固定できません。

```python
import socket
import sys

if len(sys.argv) != 2:
    sys.exit("Usage: python3 send.py INTERFACE")

iface = sys.argv[1]
if not (1 <= len(iface) <= 15) or "\0" in iface:
    sys.exit("Invalid interface name")
with socket.socket(socket.AF_INET, socket.SOCK_DGRAM) as tx:
    tx.setsockopt(socket.SOL_SOCKET, socket.SO_BINDTODEVICE,
                  iface.encode("ascii") + b"\0")
    tx.bind(("192.0.2.10", 0))
    sent = tx.sendto(b"sige7:001", ("192.0.2.20", 5005))
    print(iface, tx.getsockname(), sent)
```

`python3 send.py eth1` を実行します。送信側が表示したローカルポートと、受信側が表示した送信元ポートを照合します。`sige7:001` は 9 バイトです。戻り値の 9 が示すのはローカルのネットワークスタックがデータを受け付けたことです。受信 PC でも `192.0.2.10` から同じ内容が届いたか確認します。

## 観測結果から次の確認箇所を決める

| 観測結果 | 次の確認 |
| --- | --- |
| データ用ポートだけに該当パケットがあり、受信内容と送信元ポートも一致 | 今回の片方向通信は正常です。応答が必要な場合は復路も別に試験します。 |
| `ENODEV` または `EADDRNOTAVAIL` | アプリのネットワーク名前空間に対象インターフェースとアドレスがあるか確認します。 |
| `EPERM` または `EACCES` | 失敗した呼び出しとサービスの権限を調べます。例外を無視してデフォルトルートから送信しないでください。 |
| 送信側でパケットが見えるのに受信がタイムアウト | PC 側でもキャプチャし、配線、VLAN、ファイアウォール、待ち受けアドレスを調べます。 |

最後に異常系も試します。`noif999` というインターフェースが存在しないことを確認し、両方のキャプチャを続けながら `python3 send.py noif999` を実行します。送信前にエラーで終了し、どちらにも試験パケットが現れなければ想定どおりです。これでエラーを記録しただけで送信を続けてしまう実装を検出できます。

コンテナで動作するアプリの場合は、経路検索と送信を同じネットワーク名前空間で実行します。コンテナ内の `eth1` が仮想インターフェースの場合もあるため、ホストの物理ポートも確認してください。

## 参考資料と関連記事

- Rockchip Ethernet FAQ · 20240108 · 2 ページ、第 1 節 · SO_BINDTODEVICE
- [ArmSoM Sige7](https://www.armsom.org/sige7) · [Sige7 ハードウェア資料](https://docs.armsom.org/armsom-sige7)
- [iperf3 で送信と受信を分けて測る方法](/ja/articles/rockchip-gmac-iperf3-tx-rx-signal-quality/)
- Linux · [socket(7)](https://man7.org/linux/man-pages/man7/socket.7.html) · [ip-route(8)](https://man7.org/linux/man-pages/man8/ip-route.8.html) · [send(2)](https://man7.org/linux/man-pages/man2/send.2.html)
- [Python 3 · socket](https://docs.python.org/3/library/socket.html)
