---
title: ptp4l が s2 でも時刻差が 6 µs を超えるのはなぜか？ Sige3 での確認手順
description: RK3568 と PC の役割を入れ替えたログを使い、ArmSoM Sige3 でハードウェアタイムスタンプを確認し、P95 とピーク値から撮影開始を判断する方法を解説します。
excerpt: RK3568 と PC の役割を入れ替えたログを使い、ArmSoM Sige3 でハードウェアタイムスタンプを確認し、P95 とピーク値から撮影開始を判断する方法を解説します。
translation_key: sige3-ptp4l-s2-offset-window
slug: sige3-ptp4l-s2-offset-window
lang: ja
date: '2026-12-27'
author: ArmSoM Editorial
category: interfaces
products:
- Sige3
tags:
- RK3568B2
- Linux
- PTP
- linuxptp
- Ethernet
- ptp4l
image: /assets/fae-engineering-20261227/sige3-ptp4l-s2-offset-window-en.webp
social_image: /assets/fae-engineering-20261227/sige3-ptp4l-s2-offset-window-en.webp
social_image_alt: 最初の 20 点で 500 ns を超えたのは RK3568 側で 6 回、PC 側で 4 回。後半の 20 点では両方とも超過なし。
---

**カメラの撮影を始める前に、時刻差が許容範囲に連続して収まることを確認しましょう。** Rockchip の RK3568 クライアントの例では、最初の `s2` で時刻差は 350 ns でした。ところが 3 点目には 6221 ns、つまり 6.221 µs に達します。サーボがロックした後も推定値は変わります。許容値が 500 ns なら、最初のロックで撮影を許可するのは早すぎます。

ここでは [ArmSoM Sige3](https://www.armsom.org/sige3)（RK3568B2、Linux 6.1）での確認手順を示します。数値は資料のログを再集計したもので、Sige3 の同期精度は今回実測していません。500 ns は計算例です。実際の上限は撮影系全体で許容できる誤差から決めてください。

## タイムスタンプはどの時計から来るか

コンベヤーを流れる部品の通過時刻を 2 台の装置で記録する場面を考えます。ハードウェアタイムスタンプを使うと、`ptp4l` はクライアント側のネットワークポートの PTP ハードウェアクロック（PHC）を調整します。アプリが `clock_gettime(CLOCK_REALTIME, ...)` を呼ぶ場合は、[phc2sys の同期方向とタイムスケール](https://www.linuxptp.org/documentation/phc2sys/)を調べ、システム時計と PHC の差も別に測ります。カメラが独自の時計を持つ場合は、トリガーと露光時刻の記録元も確認します。

[ボードの資料](https://docs.armsom.org/armsom-sige3)でケーブルを接続したポートを確認し、下の `eth0` を実際のインターフェース名に置き換えます。カーネルと linuxptp のバージョンも記録しておきます。

```bash
uname -r
ptp4l -v
ip -br link
nic=eth0
ethtool -T "$nic"
```

送受信のハードウェアタイムスタンプ、ハードウェアの生の時刻を取得する機能、0 以上の `PTP Hardware Clock` 番号を確認します。足りない項目があれば[ドライバー](/ja/articles/063-rockchip-linux-gmac/)と[基板上の接続](/ja/articles/rk3568-ethernet-rgmii-qsgmii-hardware/)を調べます。ポートを変えたら再確認し、ソフトウェアタイムスタンプの結果は別に集計します。

## 役割を入れ替えてクライアントのログを取る

試行 A では PC を時刻源、RK3568 をクライアントにします。試行 B では役割を逆にし、PC 側のログを取ります。PTP ドメイン、トランスポート、遅延測定方式を両端で合わせます。[GMAC の PTP 設定手順](/ja/articles/062-rockchip-gmac-ptp1588/)に沿って安定した時刻源を用意し、クライアントの二重起動がなく、区間内で選択されたマスターの識別子が変わっていないことを確認します。

稼働中のサービスに個別のログがあれば優先して使います。次のコマンドは、隔離したテスト環境で UDPv4/E2E、ドメイン 0 を使い、同じ PHC を制御する別プロセスがない場合の例です。起動時に時計が跳ぶ場合があります。新しいディレクトリで実行し、十分な件数を取ったら Ctrl+C で止めます。B では新しいクライアントでポートを選び直し、ファイル名を `client-B.log` に変えます。

```bash
sudo ptp4l -i "$nic" -H -s -m -q 2>&1 | tee client-A.log
```

[ptp4l のマニュアル](https://www.linuxptp.org/documentation/ptp4l/)によると、`-H` はハードウェアタイムスタンプ、`-s` はクライアント専用の指定です。`-m -q` でコンソールに表示し、syslog への出力を止めます。`master offset` の直後が符号付きの時刻差（ns）です。`path delay` は経路遅延の推定値です。角括弧内の単調時計の値は同一ホスト内の間隔を調べるために使います。2 台の時計は起点が異なります。

## 平均 81 ns でも 6 回の超過がある理由

linuxptp の[サーボ状態の定義](https://github.com/richardcochran/linuxptp/blob/master/servo.h)と[ログ出力処理](https://github.com/richardcochran/linuxptp/blob/master/clock.c)では、`s0` は未ロック、`s1` はステップ補正、`s2` はロックを表します。安定判定を設定すると `s3` も現れます。各試行で最初のロックを含む連続 40 点を 1–20 点目と 21–40 点目に分けます。約 1 Hz では、20 点の先頭から末尾までの時間は約 19 秒です。

![最初の 20 点で 500 ns を超えたのは RK3568 側で 6 回、PC 側で 4 回。後半の 20 点では両方とも超過なし。](/assets/fae-engineering-20261227/sige3-ptp4l-s2-offset-window-en.webp)

*各ブロックは時刻差の絶対値 1 点分です。白線のあるオレンジ色は例に使った上限を超えた点を示します。左右は同じ試行の連続する 2 区間です。*

A1 の符号付き平均は `1621 / 20 = 81.05 ns` です。正と負の値が打ち消し合うので、各区間で絶対値を取って昇順に並べます。最近順位法による P95 は `ceil(0.95 × 20) = 19` 番目、最大値は 20 番目です。表の単位は ns で、右端には 500 ns を厳密に超えた件数を示します。

| 組 | P95 | 最大 | >500 |
|---|---:|---:|---:|
| A1 | 1875 | 6221 | 6/20 |
| A2 | 142 | 150 | 0/20 |
| B1 | 1422 | 1832 | 4/20 |
| B2 | 280 | 326 | 0/20 |

全点が許容範囲内という条件を満たすのは A2 と B2 だけです。P95 だけを見ると最大のずれを見落とします。後半の両区間が合格しても、すべての装置で起動後 20 秒待てば十分とは言えません。

## Python で手元のログを再集計する

次のコードを `windows.py` として保存します。1 ファイルに 1 ポート、1 回の試行を記録し、約 1 Hz の `ptp4l[秒.小数部]: master offset … s2 …` 形式の行を使います。`rms` の集計値から分位点は復元できないため、集計値しかなければ取り直します。スクリプトは連続する `s2` と `s3` を受け付け、ロックが外れた場合や間隔が 0.5–1.5 秒の範囲外になった場合はエラーで終了します。最初の 40 点までが対象です。時刻源の変更と再起動は別途確認してください。

```python
import re
import sys

row = re.compile(
    r'ptp4l\[(\d+\.\d+)\]:\s+master offset\s+'
    r'([+-]?\d+)\s+s(\d+)\b'
)
values = []
last = None
for line in sys.stdin:
    if 'master offset' not in line:
        continue
    match = row.search(line)
    if not match:
        sys.exit('Unexpected offset format')
    stamp, offset, state = match.groups()
    if state not in ('2', '3'):
        if values:
            sys.exit('Lock lost or unknown state')
        if state in ('0', '1'):
            continue
        sys.exit('Unknown state')
    t = float(stamp)
    if last is not None and not 0.5 <= t - last <= 1.5:
        sys.exit('Check sample interval')
    last = t
    values.append(abs(int(offset)))
    if len(values) == 40:
        break

if len(values) != 40:
    sys.exit('Need 40 locked samples')
print('window p95_ns max_ns over_500')
for i in (0, 20):
    x = sorted(values[i:i + 20])
    print(i // 20 + 1, x[18], x[19], sum(v > 500 for v in x))
```

```bash
python3 windows.py < client-A.log
python3 windows.py < client-B.log
```

出力は区間番号、P95、最大値、上限超過回数の順です。同期周期を変えている場合は、実際のログ出力間隔を確認してから判定範囲を調整します。途切れた記録はつなげないでください。

## 撮影開始をどう判断するか

観測時間と許容する超過回数を先に決めます。この例なら、直近 20 点が連続して許容範囲に収まった時点で撮影を許可します。ロック解除、時刻源の変更、欠測、超過があれば数え直します。運用中は新しい値が来るたびに判定区間を更新します。上のスクリプトで調べられるのは 2 区間だけです。

ログが良好でもトリガー時刻が合わない場合は、アプリの時計と、往路と復路の遅延差による固定のずれを確認します。両端に適切なキャプチャ入力があれば、同一の外部パルスを送り、ケーブル遅延を補正して実際のネットワーク負荷で時刻を比較します。これで入力から時刻の記録まで含めて評価できます。

参考資料は Rockchip, *ptp1588测试.pdf*、1–4 ページ、1.1–1.2 節です。版番号の記載はありません。クライアントの記録は 2 ページと 4 ページから集計しました。
