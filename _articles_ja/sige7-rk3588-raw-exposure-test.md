---
title: Sige7 で露光を変えても明るさが変わらないときの RK3588 RAW 検証
description: ArmSoM Sige7 でゲインを固定し、露光を短・長・短と切り替えて RKCIF から RAW を取得します。緑画素の中央値でセンサーの応答と ISP の処理を切り分けます。
excerpt: ArmSoM Sige7 でゲインを固定し、露光を短・長・短と切り替えて RKCIF から RAW を取得します。緑画素の中央値でセンサーの応答と ISP の処理を切り分けます。
translation_key: sige7-rk3588-raw-exposure-test
slug: sige7-rk3588-raw-exposure-test
lang: ja
date: '2026-12-24'
author: ArmSoM Editorial
category: camera
products:
- Sige7
tags:
- RK3588
- Linux
- V4L2
- Bayer
- RKCIF
image: /assets/fae-engineering-20261224/sige7-rk3588-raw-exposure-test-en.webp
social_image: /assets/fae-engineering-20261224/sige7-rk3588-raw-exposure-test-en.webp
social_image_alt: ゲインを固定して露光を 100、200、100 と変えると、計算例では緑画素の中央値が 224、384、226 と変化する
---

`exposure` を 100 から 200 に変えると、読み返した値も 200 になります。それでもプレビューのグレーカードが明るくならない場合は、**ゲインを固定し、短い露光、長い露光、元の露光の順に RKCIF から RAW を 3 枚取得します。** 2 枚目が明るくなり、3 枚目が最初と同じ程度に戻れば、センサーは反応しています。次にプレビュー側の自動露出やトーンカーブを調べます。

対象は [ArmSoM Sige7](https://www.armsom.org/sige7) の RK3588 と Rockchip Linux 5.10 BSP です。端子と OS イメージは [Sige7 の資料](https://docs.armsom.org/armsom-sige7) で確認してください。カメラは 1 台、リニア Bayer モードで手動露光が可能であり、CIF 単独で RAW を取得できることが前提です。以下の画素処理は USB カメラ、YUV 出力モジュール、複数露光の HDR には使えません。

## 露光を設定するノードと画像を取り込むノードを探す

`v4l-utils` で全メディアデバイスを調べます。センサーから D-PHY、CSI-2 を経由して、有効なリンクを対応する `stream_cif_mipi_id*` までたどります。露光を指定するのはセンサーのサブデバイスです。画素データは CIF のビデオノードから読み出します。`rkisp_mainpath` の NV12 にはすでに ISP の処理が入っています。

```bash
uname -r
v4l2-ctl --version
for m in /dev/media*; do
  echo "$m"
  media-ctl -d "$m" -p
done
```

下の `S` と `C` は例です。実機のパスに置き換え、以降のコマンドは同じ Bash セッションで実行してください。センサーが見つからなければ、まず[メディアグラフを確認](/ja/articles/pi-camera-to-rk-media-graph/)します。

```bash
S=/dev/v4l-subdev2
C=/dev/video0
v4l2-ctl -d "$S" --list-ctrls
v4l2-ctl -d "$C" --list-formats-ext
v4l2-ctl -d "$C" --get-fmt-video
```

`exposure` の最小値、最大値、刻み幅と、`analogue_gain`、`vertical_blanking` の現在値を記録します。3 項目がすべて利用でき、目的のモードで映像が出ていることを確認し、FourCC、幅、高さ、Bytes per Line も控えます。100 が 100 マイクロ秒を意味するとは限りません。ドライバーの単位を調べ、モードや垂直ブランキングを変更したら範囲を読み直します。

## 露光を変えてから元に戻す

ちらつきのない一定の光を当て、画面中央に均一な部分が来るようにつや消しのグレーカードを固定します。検証機ではプレビューと、設定を書き換える AIQ や自動露出処理を一時停止します。絞り、アナログゲイン、デジタルゲイン、フレーム周期を固定します。まず A のまま数回撮影して通常のばらつきを把握します。

![ゲインを固定して露光を 100、200、100 と変えると、計算例では緑画素の中央値が 224、384、226 と変化する](/assets/fae-engineering-20261224/sige7-rk3588-raw-exposure-test-en.webp)

*最初の露光に戻し、明るさも元に戻るかを確かめます。図の値は計算例です。*

範囲内で飽和しない値を 2 つ選びます。この例では 100 と 200 が使えると仮定し、ストリーム開始直後の 8 フレームを捨てます。反映に時間がかかる場合は枚数を増やします。書き込み可能な新しいディレクトリで実行してください。サブシェルが `raw-aba` を作成し、終了時に元の露光への復元を試みます。

```bash
(
  set -eu
  A=100
  B=200
  get_exp() {
    v4l2-ctl -d "$S" --get-ctrl=exposure | awk '$1=="exposure:" {print $2}'
  }
  old=$(get_exp)
  case "$old" in ''|*[!0-9]*) exit 1 ;; esac
  mkdir raw-aba
  cd raw-aba
  trap 'v4l2-ctl -d "$S" --set-ctrl="exposure=$old"' EXIT
  shot() {
    v4l2-ctl -d "$S" --set-ctrl="exposure=$2"
    test "$(get_exp)" = "$2"
    v4l2-ctl -d "$C" --stream-mmap=4 --stream-poll \
      --stream-skip=8 --stream-count=1 --stream-to="$1.raw"
    test -s "$1.raw"
    v4l2-ctl -d "$S" --get-ctrl=exposure,analogue_gain,vertical_blanking
    test "$(get_exp)" = "$2"
  }
  shot A1 "$A"
  shot B "$B"
  shot A2 "$A"
)
```

撮影ごとに 3 項目を比較します。ゲインやブランキングが変わった場合や露光の読み戻しが一致しない場合は、その組を除外します。読み戻し値がキャッシュに由来し、ストリーム開始時にレジスターが再設定されることもあります。疑わしい場合は連続撮影中にも読み出し、開始時の書き込み順を確認します。元の露光に戻ったことを確かめてから各サービスを再開します。

## 行末の余白を除いて緑画素を数える

[標準の BG10](https://docs.kernel.org/userspace-api/media/v4l/pixfmt-srggb10.html) はリトルエンディアンの 16 ビットのうち下位 10 ビットに 1 画素を格納します。パック形式の RAW10、上位ビット揃え、ヘッダー付きファイル、別の Bayer 配列では読み方を変えてください。幅 1920 なら 1 行の有効データは 3840 バイトです。ストライドが 4096 なら行末に 256 バイトの余白があり、高さ 1080 の画像は `4096 × 1080 = 4423680` バイトになります。

`raw-aba` の親ディレクトリで Python 3 を実行します。幅、高さ、バイト単位のストライドを実際の値に置き換えます。中央 128 × 128 の領域から Bayer 配列の 2 種類の緑画素を取り出します。出力は画像名、8192 サンプルの中央値、1023 に達したサンプル数です。長さと上位ビットだけではすべての形式違いを検出できません。

```python
from pathlib import Path
from statistics import median
from struct import unpack_from

w, h, stride = 1920, 1080, 4096
if stride < 2*w or min(w, h) < 128 or stride % 2:
    raise ValueError("Check BG10 geometry")
x0, y0 = (w//2 - 64) & ~1, (h//2 - 64) & ~1
for name in ("A1", "B", "A2"):
    data = Path("raw-aba", name + ".raw").read_bytes()
    if len(data) != stride*h:
        raise ValueError("Check frame length and stride")
    green = []
    for dy in range(128):
        row = unpack_from("<128H", data, (y0+dy)*stride + 2*x0)
        if max(row) > 1023:
            raise ValueError("Check packing or bit alignment")
        green.extend(row[1-(dy % 2)::2])
    print(name, median(green), green.count(1023))
```

黒レベルを 64 と仮定すると、中央値 224、384、226 は補正後に 160、320、162 となります。B は A1 の 2 倍、A2 と A1 の差は 2 です。倍になると期待できるのは、実際の黒レベルが分かり、設定値が積分時間に比例し、センサーが線形領域で動作する場合です。合成データによる計算例なので、合否のしきい値には使えません。

## 結果に応じて次の調査先を決める

| 観察結果 | 次の確認 |
| --- | --- |
| A2 復帰 | AIQ と階調 |
| RAW が一定 | ノードと初期化 |
| A2 にずれ | 光源と遅延 |
| 異常値 | データ配置 |

RAW が反応しても NV12 が変わらない場合は AIQ の介入時点を確認します。RAW も変わらなければ、暗すぎる領域と飽和を除外し、露光単位と開始時のレジスターを調べます。A2 が戻らなければ自動ゲインが無効か確認し、捨てる枚数を増やします。長さが不一致の場合や 1023 を超える値が出た場合は集計を止め、パッキングとビット位置を確認してください。

B の変化が A でのばらつきを明らかに上回り、A2 がその範囲に戻ることを繰り返し確認します。原因に応じて[センサードライバーの制御](/ja/articles/182-rockchip-camera-driver/)と[自動露出と 3A](/ja/articles/077-rockchip-isp30-3a/)を参照してください。

## 適用範囲と参考資料

Rockchip, *Rockchip Quick Start For Camera*, V1.0.0 (2024-04-07)、1、8–10、11–12、14、17–19 ページ。原資料は Linux 4.19 以降の複数の Rockchip 製品を対象としています。ブランキングとフレーム周期の関係は [Linux カメラセンサーの資料](https://docs.kernel.org/userspace-api/media/drivers/camera-sensor.html)にあります。ここで確認した応答とは別に画質の校正が必要です。
