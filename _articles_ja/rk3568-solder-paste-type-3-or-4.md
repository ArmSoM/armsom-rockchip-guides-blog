---
title: RK3568 基板のはんだペーストは Type 3 と Type 4 のどちらを選ぶか
description: ボールピッチが 0.65 mm なら粒度の候補は二つあります。幅 200 µm と 185 µm の開口を例に、Type 4 で試し刷りに進める条件とメタルマスクの再確認が必要な条件を整理します。
excerpt: ボールピッチが 0.65 mm なら粒度の候補は二つあります。幅 200 µm と 185 µm の開口を例に、Type 4 で試し刷りに進める条件とメタルマスクの再確認が必要な条件を整理します。
translation_key: rk3568-solder-paste-type-3-or-4
slug: rk3568-solder-paste-type-3-or-4
lang: ja
date: '2026-12-29'
author: ArmSoM Editorial
category: production
products:
- Sige3
tags:
- RK3568
- RK3568B2
- SMT
- SAC305
- BGA
- SPI
image: /assets/fae-engineering-20261229/rk3568-solder-paste-type-3-or-4-en.webp
social_image: /assets/fae-engineering-20261229/rk3568-solder-paste-type-3-or-4-en.webp
social_image_alt: 幅 200 µm の長方形開口に上限径の粒子を 5 個並べると、Type 3 は 25 µm はみ出し、Type 4 は 10 µm の余裕がある。
---

**メタルマスクで最も狭い長方形の開口幅が 200 µm なら、まず Type 4 で試し刷りを検討します。** 同じマスクに幅 185 µm の開口もあれば、先にその箇所をマスクメーカーと確認してください。RK3568 のボールピッチだけを見ていると、この差を見落としがちです。

[ArmSoM Sige3](https://www.armsom.org/sige3) の搭載 SoC は RK3568B2 です。型番は [Sige3 ハードウェア資料](https://docs.armsom.org/armsom-sige3) で確認できます。ここでは同じシリーズの SoC を使うカスタム基板の試作を想定します。二つの開口寸法は仮定値で、Sige3 の量産用マスクの仕様や実測値を示すものではありません。実装済み基板を購入する場合、この選定は不要です。

## 基板上のどの部品を基準に粒度を決めるか

SAC305 は合金組成を、Type 3 と Type 4 ははんだ粉末の粒度を表します。どちらも SAC305 と表示されたペーストでも、印刷時の挙動は変わります。まず注文型番とパッケージ図を照合し、[RK3568 の外形とボール配置](/ja/articles/rk3568-package-pin-reference/) を確認します。0.65 mm は隣り合うボールの中心間距離です。開口の形状と幅、局所的な板厚はメタルマスクの図面で確認します。

Rockchip はピッチ 0.80 mm と 0.65 mm に Type 3～Type 4、0.50 mm と 0.40 mm に Type 4 を挙げています。同じ面にピッチ 0.40 mm のコネクターがあり、一度に印刷するなら Type 4 が第一候補になります。コネクターや小型の受動部品も含めて、印刷条件が最も厳しい開口を探します。

## 短辺 200 µm の開口にどれだけ余裕があるか

[Indium の粉末とマスクの設計ガイド](https://www.indium.com/wp-content/uploads/2025/03/Powder-Choice-and-Stencil-Design-Guidelines-APPNOTE-97742-A4-R4-1.pdf)（Form 97742、R4、1 ページ）では、長方形の開口の短辺に粒度範囲の上限径の粒子が 5 個並ぶかを目安にしています。短辺から上限径の 5 倍を引いて余裕を求めます。表の単位はすべて µm です。

| 種類 | 粒径 | 上限 × 5 | 余裕 |
|---|---:|---:|---:|
| Type 3 | 25–45 | 225 | −25 |
| Type 4 | 20–38 | 190 | +10 |

![幅 200 µm の長方形開口に上限径の粒子を 5 個並べると、Type 3 は 25 µm はみ出し、Type 4 は 10 µm の余裕がある。](/assets/fae-engineering-20261229/rk3568-solder-paste-type-3-or-4-en.webp)

*青い破線は開口の両端を示します。図では各粒度区分の上限径で円を描いています。実際のペーストでは粒子の大きさも並び方も一定ではありません。*

10 µm の余裕は加工公差で消えることがあります。仕上がり幅の下限が 188 µm なら、188 − 190 = −2 µm です。図面上の 200 µm に加え、完成した開口の最小幅と公差をメーカーに確認します。円形と正方形には同ガイドで別の目安が示されているため、今回の計算から除外します。

## Python でマスクの開口一覧を点検する

同じ面を一度に印刷する長方形の開口だけを抽出します。単位をマイクロメートルにそろえ、短辺、長辺の順に `rect.csv` に書き出します。例えば 0.200 mm は 200 と入力します。次の部品番号は架空の例です。

```text
ref,short_um,long_um
J1,200,450
U2,185,400
```

次のコードを `check_rect.py` として保存します。Python 3.9 以降の標準ライブラリを使います。寸法がゼロの場合、正方形の場合、短辺と長辺の順序が逆の場合は、該当する部品番号を示して停止します。入力を修正して再実行してください。

```python
import csv
from decimal import Decimal

with open("rect.csv", encoding="utf-8-sig", newline="") as f:
    for row in csv.DictReader(f):
        a = Decimal(row["short_um"])
        b = Decimal(row["long_um"])
        if not (a.is_finite() and b.is_finite() and 0 < a < b):
            raise ValueError(row["ref"])
        for grade, d in [(3, 45), (4, 38)]:
            margin = a - 5 * d
            print(row["ref"], f"T{grade}", f"{margin:+f}", "um")
```

両方のファイルを置いたディレクトリで実行します。

```bash
python3 check_rect.py
```

出力の `um` は µm を表し、符号付きの数値が余裕です。

```text
J1 T3 -25 um
J1 T4 +10 um
U2 T3 -40 um
U2 T4 -5 um
```

Type 4 の場合、J1 は 10 µm 余りますが U2 は 5 µm 足りません。U2 の寸法に銅箔ランドの幅を転記していないか、単位は正しいか、マスクを部分的に薄くしているかを確認します。板厚を薄くすると版離れは変わりますが、幅の余裕は −5 µm のままです。寸法を確認したら、マスクとペーストの両メーカーに相談します。開口を安易に広げるとブリッジを招くおそれがあります。

## 09:00 に冷蔵庫から出した容器をいつ開けるか

RK3568 の資料には SAC305、フラックス比率 10%～11.5%、冷蔵温度 2～10 °C、常温に戻す時間 3～4 時間とあります。使用するペーストの技術データシート（TDS）、ロット、保管履歴を照合します。09:00 に取り出したら 12:00 から 13:00 の間に温度を確認します。密封したまま自然に室温に戻し、まだ冷たい場合は強制加熱を避け、開封を遅らせます。取り出し、温度確認、開封、マスクへの供給時刻を記録し、開封後とマスク上の使用可能時間を別々に管理します。[Kester の取り扱いガイド](https://www.kester.com/Portals/0/Documents/Knowledge%20Base/Kester-Solder-Paste-Handling-Guidelines-Solder-Paste-Americas-EN-24Jun21-RB.pdf?ver=2021-07-01-112336-357) 2 ページも参照してください。

## 試し刷りの判定に残す記録

1. **部品ごとの測定値。** マスクの版数、スキージ条件、基板の支持条件を固定します。はんだ印刷検査（SPI）で J1、U2 と比較用の開口群の体積、面積、位置ずれを記録します。連続印刷時と停止後の最初の 1 枚を比較し、製品ごとの承認済み基準で判定します。
2. **不良の分布。** U2 だけが継続して少量なら、目詰まり、開口壁、版離れを確認します。複数箇所で同じ方向にずれる場合は位置合わせと基板支持を先に調べます。[マスク厚と転写量の計算例](/ja/articles/rk3588-stencil-paste-transfer-spi/) には対象基板の寸法を当てはめてください。
3. **リフローの実測曲線。** RK3568 向け SAC305 の参考値は 220 °C を超える時間が 60～90 秒、ピークが 245 ± 5 °C です。基板上の測定結果をペーストの TDS と各部品の耐熱条件に照らし、承認済みの印刷記録と一緒に [量産チェックリスト](/ja/articles/rockchip-hardware-production-checklist/) に残します。

参照資料は Rockchip, *RK3568 Reflow*（公開資料、版数と日付の記載なし）1 ページの §1 はんだペーストの使用方法および §2 SMT リフローです。量産前には実際の RK3568B2 の注文型番に対応する最新のパッケージ図と実装資料を確認してください。
