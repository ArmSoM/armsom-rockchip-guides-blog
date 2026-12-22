---
title: Sige7 NAS で /dev/sdb に読み取りエラー。どの SATA ベイを確認する？
description: ArmSoM Sige7 で SATA ディスクの WWN、シリアル番号、udev の ID_PATH を記録し、再起動前の警告がどのベイに対応するかを調べます。
excerpt: ArmSoM Sige7 で SATA ディスクの WWN、シリアル番号、udev の ID_PATH を記録し、再起動前の警告がどのベイに対応するかを調べます。
translation_key: sige7-nas-sata-drive-bay-mapping
slug: sige7-nas-sata-drive-bay-mapping
lang: ja
date: '2026-12-22'
author: ArmSoM Editorial
category: storage
products:
- Sige7
tags:
- RK3588
- NAS
- Linux
- PCIe
- SATA
- udev
image: /assets/fae-engineering-20261222/sige7-nas-sata-drive-bay-mapping-en.webp
social_image: /assets/fae-engineering-20261222/sige7-nas-sata-drive-bay-mapping-en.webp
social_image_alt: Sige7 の 4 ベイ NAS で、ベイ 03 の WWN は W7、接続経路は P2 のまま、再起動後にデバイス名が sdb から sdc に変わる例
---

昨夜、監視ツールが `/dev/sdb` の読み取りエラーを通知しました。今朝はすでに NAS が再起動しています。**警告が出た時点の記録から WWN または一意のシリアル番号を探し、現在の接続経路をベイの対応表と照合します。** 古いデバイス名しか残っていないなら、交換は保留してください。今日の `/dev/sdb` は別のディスクかもしれません。

ここでは RK3588 搭載の [ArmSoM Sige7](https://www.armsom.org/sige7) を例にします。[ボードの仕様](https://docs.armsom.org/armsom-sige7)によると M.2 Key M スロットには PCIe 3.0 ×4 が出ています。PCIe から SATA への変換には、別途動作を確認したコントローラー、ドライバー、ケーブル、ディスク用電源を使います。パッシブケーブルだけではプロトコルを変換できません。対象は systemd-udev、util-linux、Python 3.8 以降が入った Linux で、各ディスクが個別に見える構成です。

## 1. ディスクの識別子とベイ番号を分けて記録する

Rockchip の資料では、複数の PCIe コントローラーに SATA チップを接続した構成を取り上げています。初期化が並行して進むと、準備が整う順序によってディスクのグループごとに名前が変わる場合があります。拡張カードが 1 枚でも対応表は役立ちます。名前が変わっただけでコントローラーの故障とは判断できません。

![Sige7 の 4 ベイ NAS で、ベイ 03 の WWN は W7、接続経路は P2 のまま、再起動後にデバイス名が sdb から sdc に変わる例](/assets/fae-engineering-20261222/sige7-nas-sata-drive-bay-mapping-en.webp)

*W7 と P2 は説明用の略記です。03 は筐体の表示で、P2 との対応は実際の配線を調べて決めます。*

アレイを組む前に、シリアル番号が読める予備ディスクでベイを一つずつ確認します。移動のたびに正常にシャットダウンして電源を切ります。トレイとケーブルの両端に筐体のベイ番号を付けてください。本番用ディスクの装着後に、各ディスクのシリアル番号と WWN の全桁、経路、ベイ番号、配線写真を別のマシンに保存します。

- **どのディスクか**を調べるには、`ID_WWN` と `/dev/disk/by-id/` のリンクを確認します。WWN がなければ、`ID_SERIAL_SHORT` が重複せず、現物のラベルと一致するかを確かめます。ファイルシステムを複製すると UUID も複製される場合があります。
- **どこに接続したか**は `ID_PATH` と `/dev/disk/by-path/` で確認します。スロット、カード、ケーブルを変更したら再点検します。筐体側でケーブルを入れ替えると、OS から見える経路が同じでもベイの対応が変わります。

## 2. 起動ごとにディスク情報を読み取る

すべての対象ディスクに電源が入り、認識されるまで待ちます。次の `sdb` は現在のディスク全体の名前に置き換えます。順にデバイス一覧、udev の属性、sysfs から親コントローラーまでの経路を確認できます。

```bash
udevadm settle && lsblk -d -o NAME,TYPE,SIZE,MODEL,SERIAL,WWN,TRAN
udevadm info --query=property --name=/dev/sdb
readlink -f /sys/class/block/sdb
```

`udevadm settle` は現在のイベントキューが空になるまで待ちます。その後にディスクが現れることもあります。次のコードを `bays.py` として保存してください。`sdX` 形式のディスク全体だけを調べ、パーティションと NVMe は除外します。USB や SAS も含まれるため、結果は対象コントローラーの経路で絞ります。ハードウェア RAID が論理ボリュームだけを公開している場合は、コントローラー側のベイ一覧を使います。

```python
from datetime import datetime, timezone
from pathlib import Path
import re
import subprocess

subprocess.run(["udevadm", "settle"], check=True)
boot = Path("/proc/sys/kernel/random/boot_id").read_text().strip()
stamp = datetime.now(timezone.utc).isoformat()
rows = []
for node in Path("/sys/class/block").glob("sd*"):
    if not re.fullmatch(r"sd[a-z]+", node.name):
        continue
    dev = "/dev/" + node.name
    raw = subprocess.check_output(
        ["udevadm", "info", "--query=property", "--name=" + dev],
        text=True
    )
    props = dict(s.split("=", 1) for s in raw.splitlines() if "=" in s)
    keys = ("ID_PATH", "ID_WWN", "ID_SERIAL_SHORT")
    rows.append([props.get(k) or "-" for k in keys] + [dev])

if not rows:
    raise SystemExit("No sd disks found")
print("#", stamp, boot)
print("PATH", "WWN", "SERIAL", "DEVICE", sep="\t")
for row in sorted(rows):
    print(*row, sep="\t")
```

管理下のディレクトリで、既存ファイルと重ならない名前を使います。最初の記録は NAS の外にも保管します。先頭行には警告ログと照合するための UTC 時刻とブート ID が入ります。

```bash
python3 bays.py > boot-A.tsv && cat boot-A.tsv
```

次の計画再起動では配線を変えず、全ドライブが認識されてから再度取得します。取得中に機器が接続または切断された場合やコマンドが失敗した場合は、結果を破棄してやり直します。

```bash
python3 bays.py > boot-B.tsv && diff -u boot-A.tsv boot-B.tsv
```

先頭行は毎回変わります。`diff` の終了コード 1 は差分があることを示します。データ行を比較してください。ハイフンは属性の欠落を示し、識別には使えません。

## 3. ディスクと経路の両方から差分を読む

警告時の記録を `03 / P2 / W7 / sdb` とします。まず W7 を探し、次に P2 に何が接続されているかを調べます。

| 現在の状態 | 次の確認 |
|---|---|
| W7、P2、sdc | ベイ 03 のエラー履歴 |
| W7 が P4 へ | 配線とポートの変更 |
| P2 に W9 | 交換履歴と W7 の所在 |
| ID の欠落や重複 | 交換を保留して再確認 |

最初の行では、配線が変わらず識別子が一意であることが前提です。名前が変わっても読み取りエラーが解消したとは限りません。カードや配線を変更した場合は、ポートとトレイの対応を調べ直します。W7 が見つからない場合は全経路を検索し、電源、接続、識別子が正しく伝わるかどうか、現物のラベルを確認します。

4 台見えていても、元の 1 台が消えていることがあります。以前が W1、W3、W5、W7、現在が W1、W3、W5、W9 なら、以前の集合から現在の集合を引くと W7 が残ります。逆に引くと W9 が残ります。台数だけではこの変化を見逃します。

## 4. ディスクを取り外す前の最終確認

警告時刻とブート ID を当時のデバイス名に照らし合わせます。同じ起動中でも、切断後の再接続で名前が変わることがあります。警告を出す際に WWN、シリアル番号、経路も記録するよう監視を設定しましょう。現物の表示、保守履歴、現在の経路を突き合わせます。オフラインのディスクはアレイの構成記録とトレイの表示も確認します。

バックアップ、冗長性、再構築の状態を確認し、ストレージの保守手順に従います。接続経路全体でホットスワップがサポートされていると確認できなければ、正常にシャットダウンして電源を切ってから作業してください。

## 5. 参考資料と関連記事

- Rockchip, *Rockchip Linux PCIe Trouble Shooting Guide*, RK-KF-YF-C63, V1.0.0 (2026-03-05), §2.6.1、50–51 ページ。資料は列挙順を扱います。ベイの対応表とスクリプトは本記事の応用例です。
- Linux マニュアル [lsblk](https://man7.org/linux/man-pages/man8/lsblk.8.html) と [udevadm](https://man7.org/linux/man-pages/man8/udevadm.8.html)。
- [Rockchip PCIe の構成とトラブルシューティング](/ja/articles/107-rockchip-pcie/) · [Sige7 で 2 台のディスクを使う NAS の配線](/ja/articles/pi5-sige7-nas-wiring/)。
