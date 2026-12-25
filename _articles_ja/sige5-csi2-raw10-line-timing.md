---
title: Sige5 の CSI-2 で 1 行の転送が 12 µs でも 1 フレームに 33 ms かかる理由
description: ArmSoM Sige5 の RK3576 を例に、RAW10 の転送時間を計算します。V4L2 とオシロスコープを使い、画素の転送時間、行周期、フレーム周期を切り分けます。
excerpt: ArmSoM Sige5 の RK3576 を例に、RAW10 の転送時間を計算します。V4L2 とオシロスコープを使い、画素の転送時間、行周期、フレーム周期を切り分けます。
translation_key: sige5-csi2-raw10-line-timing
slug: sige5-csi2-raw10-line-timing
lang: ja
date: '2026-12-25'
author: ArmSoM Editorial
category: camera
products:
- Sige5
tags:
- RK3576
- Linux
- V4L2
- CSI-2
- D-PHY
- RAW10
image: /assets/fae-engineering-20261225/sige5-csi2-raw10-line-timing-en.webp
social_image: /assets/fae-engineering-20261225/sige5-csi2-raw10-line-timing-en.webp
social_image_alt: D-PHY の 2 レーンで RAW10 の 1 行分を 12 µs または 30 µs で送る計算例。次の行は 29.63 µs 後に始まる
---

**12 µs は 1 行の有効画素を送る時間です。33.33 ms はフレームの開始から次の開始までの時間です。** オシロスコープで観測した短いバーストの幅を 1080 倍すると、転送の合間が抜け落ちます。まず隣り合う行の同じ位置にカーソルを合わせ、次に時間軸を広げてフレームの開始間隔を測ります。

対象は [ArmSoM Sige5](https://www.armsom.org/sige5) の RK3576 と Linux 6.1 BSP です。[ボードの仕様](https://docs.armsom.org/armsom-sige5)には 4 レーンの MIPI CSI 入力が 2 系統あります。ここでは片方の入力でデータレーンを 2 本使う例を考えます。リニア RAW10、仮想チャネルは 1 つ、有効な各行をロングパケット 1 個に収め、一定の行周期で送る前提です。実際に選択できるモードはカメラモジュールの仕様書で確認してください。

## センサーが送る形式を調べる

`v4l-utils` を導入したボードで、センサーから D-PHY、CSI-2 受信部を経由して CIF のキャプチャノードまで有効なリンクをたどります。複数のカメラがある場合は、先に [VICAP と物理端子を対応付けます](/ja/articles/rockchip-vicap-camera-channel-mapping/)。

```bash
uname -r
v4l2-ctl --version
for m in /dev/media*; do
  echo "$m"
  media-ctl -d "$m" -p
done
```

以下のパスは例です。センサーのサブデバイスと対応するビデオノードに置き換え、後のキャプチャも同じシェルで実行します。

```bash
S=/dev/v4l-subdev2
C=/dev/video0
v4l2-ctl -d "$S" --list-ctrls-menus
v4l2-ctl -d "$C" --get-fmt-video
```

ビット深度はセンサー出力パッドのメディアバス形式で確認します。メモリには 1 画素が 16 ビットで格納される場合も、NV12 に変換される場合もあります。そのバッファのストライドから伝送量を求めると誤差が生じます。[基板の配線](/ja/articles/rk3576-camera-hardware-design/)、デバイスツリーのエンドポイント、選択したセンサーモードの 3 点でレーン数を照合します。

V4L2 の `link_frequency` が整数メニューの場合は、現在のインデックスに対応する周波数を Hz 単位で読みます。項目がなければモード表を見ます。[D-PHY の計算式](https://docs.kernel.org/driver-api/media/tx-rx.html)ではリンク周波数 400 MHz から 1 レーン当たり 800 Mb/s が得られます。センサーの外部基準クロック、画素アレイの読み出し速度、リンク周波数は区別してください。

## 次の行までに転送できるか

1920 × 1080、30 fps で、垂直ブランキングを含む総行数を 1125 とします。RAW10 は 4 画素を 5 バイトに詰めるので、1 行は `1920 ÷ 4 × 5 = 2400` バイトです。2 レーン合計で 1600 Mb/s なら 19200 ビットを 12 µs で送れます。

フレーム周期は `1 ÷ 30` 秒です。これを 1125 で割ると行周期は約 29.63 µs になります。センサーモードの総行数を使ってください。出力の高さだけではブランキングが抜けます。クロップや画素加算を使う場合は[センサーのタイミング計算](https://docs.kernel.org/userspace-api/media/drivers/camera-sensor.html)に従って、行長、ブランキング、画素レートを照合します。

![D-PHY の 2 レーンで RAW10 の 1 行分を 12 µs または 30 µs で送る計算例。次の行は 29.63 µs 後に始まる](/assets/fae-engineering-20261225/sige5-csi2-raw10-line-timing-en.webp)

*行周期は上下とも同じです。上段では 17.63 µs 余ります。下段では画素データだけで 0.37 µs 超過します。*

リンク周波数を仮に 160 MHz に下げると、合計 640 Mb/s です。有効画素の平均 622.08 Mb/s を超えていますが、1 行の転送に 30 µs かかるため次の行に間に合いません。この周期では画素だけで `19200 × 1125 × 30 = 648 Mb/s` が必要です。さらにパケットヘッダー、チェックサム、高速モードへの遷移に時間がかかります。

次の計算をパソコンで Python 3 を使って実行します。`margin` が負ならこの組み合わせは成立しません。正の場合は、その残り時間にプロトコルの処理や空き時間を収める必要があります。

```python
w, h, fps, vtotal = 1920, 1080, 30, 1125
lanes, bpp = 2, 10
assert w % 4 == 0 and vtotal >= h
line_bits = w * bpp
line_us = 1e6 / (fps * vtotal)
print("bytes/line", line_bits // 8)
print("payload Mb/s", line_bits * h * fps / 1e6)
print("line us", round(line_us, 3))
print("frame ms", round(1000 / fps, 3))

for link_mhz in (400, 160):
    total_mbps = 2 * link_mhz * lanes
    payload_us = line_bits / total_mbps
    print(f"{total_mbps} Mb/s  {payload_us:.2f} us  "
          f"margin {line_us - payload_us:+.3f} us")
```

## 波形を 3 段階で測る

1. データレーンを 1 目盛り 5 µs から観測し、高速転送のまとまりを 1 つ見つけます。実際の波形には付加情報も含まれるため、通常は画素だけの計算値より長くなります。連続クロックだけでは行の境界が分かりません。
2. 有効画像内の同種のパケットを選び、1 個目の開始から 11 個目の開始までを測って 10 で割ります。これで 10 行分の平均間隔が求まります。垂直ブランキングをまたがないようにします。
3. 1 目盛り 10 ms に切り替え、同じ仮想チャネルのフレーム開始間隔を測ります。境界が曖昧ならプロトコルデコーダーでフレーム開始パケットを確認します。波形の幅だけではデータ型を特定できません。

経路を設定し、キャプチャノードが空いている状態でカーネルログを保存します。次に 300 フレームを取得し、新しいメッセージを比較します。30 fps なら約 10 秒に起動やスケジューリングの時間が加わります。

```bash
v4l2-ctl -d "$C" --stream-mmap=4 --stream-poll \
  --stream-count=300 --stream-to=/dev/null
dmesg | grep -Ei 'rkcif|csi.?2|dphy|sot|ecc|crc' | tail -n 40
```

## 結果から次の確認先を選ぶ

| 現象 | 確認先 |
| --- | --- |
| 転送が長い | 深度とレーン数 |
| 行周期が長い | 行長と画素速度 |
| フレームのみ遅い | 垂直帰線と露光 |
| 周期正常でエラー | 受信設定と波形 |

周期が想定どおりでも SoT、ECC、CRC のエラーが増える場合は、実際の送信速度、受信設定、ケーブルの接続を確認します。低速で比較する場合はセンサーが対応するモードを選び、送受信の設定を合わせます。受信側の値だけを変えても送信速度は変わりません。

モード、レーン数、行周期、フレーム周期、取得枚数、エラーの増分を記録します。繰り返し測定し、各周期がモジュールの許容範囲に入り、毎回 300 枚取得でき、新たな伝送エラーがないことを確認します。アプリだけでフレームが落ちる場合は[バッファとメモリ使用量](/ja/articles/rk3576-camera-memory-budget/)を調べます。

## 適用範囲と資料

Rockchip, *MIPI CSI2 Waveform Analysis (FAE)*, v1.0 (2022-09-04)、草稿、1、4–9、11–14 ページ。数値はすべて計算例で、ボードでの実測は行っていません。C-PHY、複数露光の HDR、仮想チャネルの混在、バッファ付きブリッジでは実際のパケット順序に合わせた計算が必要です。
