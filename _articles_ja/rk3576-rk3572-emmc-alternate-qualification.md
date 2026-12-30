---
title: RK3576 で量産評価済みの 64 GB eMMC を RK3572 でもそのまま採用できるか
description: 同じ 64 GB、eMMC 5.1、11.5 × 13 mm の 2 品種でも、SoC を替えると評価状況が逆転します。型番の照合から Linux での実機確認、イメージの容量判定までを解説します。
excerpt: 同じ 64 GB、eMMC 5.1、11.5 × 13 mm の 2 品種でも、SoC を替えると評価状況が逆転します。型番の照合から Linux での実機確認、イメージの容量判定までを解説します。
translation_key: rk3576-rk3572-emmc-alternate-qualification
slug: rk3576-rk3572-emmc-alternate-qualification
lang: ja
date: '2026-12-30'
author: ArmSoM Editorial
category: storage
products:
- CM5
tags:
- RK3576
- RK3572
- eMMC
- AVL
- Linux
- BOM
image: /assets/fae-engineering-20261230/rk3576-rk3572-emmc-alternate-qualification-en.webp
social_image: /assets/fae-engineering-20261230/rk3576-rk3572-emmc-alternate-qualification-en.webp
social_image_alt: HIKSEMI の品種は RK3576 で T/A、RK3572 で S/A。GRSILICAN の品種はその逆になる。
---

**RK3576 での評価結果だけでは採用を決められません。** RK3572 の列で同じ発注型番を確認してください。T/A から S/A に変わる場合、量産前に移行先での互換性評価が残っています。試作機が一度起動しただけでは、この評価を完了したことにはなりません。

[ArmSoM CM5](https://www.armsom.org/cm5) の [ハードウェア資料](https://docs.armsom.org/armsom-cm5) には、RK3576 と 64 GB のオンボード eMMC を搭載する構成があります。実装済みモジュールを購入する場合は、モジュール型番、基板リビジョン、ロットを指定して供給元に部品の変更履歴を確認します。ここでは RK3576 案件の記録を基に RK3572 カスタム基板の部品表（BOM）を見直します。以下の 2 品種は選定例であり、CM5 の実装部品を示すものではありません。モジュールのはんだ付けをやり直す必要もありません。

## 同じ仕様の 2 品種を個別に審査する理由

Rockchip の認定部品リスト（AVL）19 ページには、64 GB、3D TLC、eMMC 5.1、外形 11.5 × 13 mm の部品が 2 行続けて載っています。見積書から末尾の記号まで含む発注型番を審査記録に転記します。

- **A** は HIKSEMI の `HSEMSDY9S2B64G` です。
- **B** は GRSILICAN の `SCEMMC064GYW96` です。

| 品種 | RK3576 | RK3572 |
|---|---|---|
| A | T/A | S/A |
| B | S/A | T/A |

![HIKSEMI の品種は RK3576 で T/A、RK3572 で S/A。GRSILICAN の品種はその逆になる。](/assets/fae-engineering-20261230/rk3576-rk3572-emmc-alternate-qualification-en.webp)

*発注型番で行を特定し、採用先の SoC の列を読みます。公称容量、インターフェースのバージョン、パッケージ寸法は両品種で共通です。*

2 ページの凡例では、**T/A** はそのプラットフォームで試験を完了し、量産に進める状態を表します。**S/A** はサンプルの信頼性試験に合格し、量産前にプラットフォームとの互換性試験が必要な状態です。量産中の部品には別の記号 **√** を使います。S/A だけを見て試験不合格と判断することはできません。

A を継続採用する場合は、RK3572 の互換性評価報告書を入手する担当者を決め、該当する基板リビジョンとブートファームウェアの版を記録します。日程を優先する場合は B から実装評価を始められます。どちらもボール配置、電源、タイミングの確認が必要です。[RK3576 の eMMC 電源と配線](/ja/articles/rk3576-emmc-hardware-design/) と [RK3572 のストレージおよび起動設計](/ja/articles/rk3572-storage-boot-design/) を比較し、変更点を残します。

## 試作機でどのデバイスを見ているか

以下は sysfs が利用できる Linux 6.1、Bash、util-linux、GNU coreutils を想定した読み取り専用の確認手順です。[lsblk](https://man7.org/linux/man-pages/man8/lsblk.8.html) でブロックデバイスを列挙し、[findmnt](https://man7.org/linux/man-pages/man8/findmnt.8.html) で稼働中のルートファイルシステムのマウント元を調べます。

```bash
uname -r
lsblk -b -o NAME,TYPE,SIZE,MOUNTPOINT
findmnt -n -o SOURCE --target /
```

ルートファイルシステムが NVMe、SD カード、マッピングされたデバイスにある場合は、別途記録してください。`/` のマウント元から分かるのは現在のルートの所在です。ブートローダーの読み込み元は起動時のシリアルログでも確認します。`mmcblk0` が常にオンボード eMMC とは限りません。

```bash
for dev in /sys/block/mmcblk*; do
    id=${dev##*/mmcblk}
    case "$id" in ''|*[!0-9]*) continue ;; esac
    card="$dev/device"
    [ "$(cat "$card/type" 2>/dev/null)" = MMC ] || continue
    printf '%s\n' "${dev##*/}"
    for key in name manfid oemid; do
        value=$(cat "$card/$key" 2>/dev/null) || value='?'
        printf '  %s=%s\n' "$key" "$value"
    done
done
```

このループは `mmcblk` の後に数字だけが続くデバイスを対象とし、SD、パーティション、`boot0`、`boot1`、`rpmb` を除外します。[Linux の MMC 属性一覧](https://docs.kernel.org/6.1/driver-api/mmc/mmc-dev-attrs.html) によると、`name` は製品名、`manfid` はメーカー ID、`oemid` は OEM ID です。基板リビジョン、ロット、起動ログとともに保存します。完全な発注型番は入荷ラベルと実装履歴を照合して特定します。短い製品名だけで A と B を確実に識別することはできません。

何も表示されない場合は、`lsblk` に MMC デバイスがあるか、`device/type` を読み取れるか確認します。疑問符は属性の読み取り失敗を示します。代替品の評価に進む前に、欠けた情報を補います。

## 同じ 64 GB でもディスクイメージが収まらないのはなぜか

A、B の実容量とは無関係の仮定値で計算します。対象基板向けに用意した**非圧縮のディスク全体の RAW イメージ**を使います。ホスト上で `stat -c %s board.img` によりファイル長を取得し、基板上で `lsblk -b` の eMMC 本体の SIZE を読みます。パーティションの容量、ファイルシステムの空き容量、圧縮ファイルのサイズは使用しません。

引数はイメージ長、デバイス容量の順で、どちらもバイト単位です。次の Python 3 の例は計算だけを行います。

```bash
python3 - 62914560000 62537072640 <<'PY'
import sys
image, target = map(int, sys.argv[1:])
if min(image, target) <= 0:
    raise SystemExit("Check both sizes")
gap = target - image
print(f"{gap:+d} bytes ({gap / 2**20:+.2f} MiB)")
print("TOO LARGE" if gap < 0 else "SIZE ONLY: OK")
PY
```

```text
-377487360 bytes (-360.00 MiB)
TOO LARGE
```

書き込み先のユーザー領域が **360 MiB** 足りません。元のファイルシステムに空きブロックがあっても、全領域をそのままコピーすると末尾を超えます。最小容量のデバイスに合わせてパーティション構成とイメージを作り直し、最終パーティションの終端とバックアップ GPT の位置を確認します。ファイル末尾を切り捨ててはいけません。差がゼロ以上でも、確認できるのは容量だけです。起動は別途検証します。スパースイメージや更新パッケージでは、展開後のパーティションごとの書き込み範囲を調べます。

## 量産移行の判断に必要な記録

1. **比較用の基板を用意する。** 対象基板のリビジョン、ブートファームウェア、カーネル、デバイスツリー、イメージを固定し、承認済みの部品を載せた基板を比較用に残します。発注型番、ロット、ユーザー領域のバイト数、実際のバスモードを記録します。
2. **最初の異常が出る段階を特定する。** コールドブート時に時々認識しない場合は、電源投入順、リセット、ブートローダーの認識ログを確認します。Linux 起動後にだけタイムアウトや CRC エラーが出る場合は、バスモードと負荷を比較し、電源と信号品質を調べます。[EXT_CSD の寿命指標](/ja/articles/emmc-ext-csd-life-estimate-bands/) は消耗の目安であり、プラットフォームの互換性までは分かりません。
3. **合否基準を事前に決める。** サンプル数、温度範囲、電源再投入と再起動の回数、負荷、データ照合方法を定めます。予定した起動がすべて成功し、データが一致し、原因不明のタイムアウトや CRC エラーが残っていないことを確認します。S/A には対象プラットフォームの互換性評価報告書も添付し、承認者と対象ロットを記載します。

## どの版のリストを確認するか

出典は *Rockchip EMMC Approved Vendor List*, Ver 1.98 (2026-08-28) です。1 ページに版と日付、2 ページに凡例、7 ページに 1.95 での RK3572 追加履歴、19 ページに 2 品種の評価状況があります。旧版に対象の列がない場合は新版を入手してください。列の欠落だけで非対応とは判断できません。今回は 2 品種の実機試験を行っていません。調達時には最新リストとプロジェクトの評価報告書を照合してください。
