---
title: 停電後に Linux は起動するのに設定が空になる。Forge1 の保存手順
description: Forge1 のデータ領域をマウントできても設定が 0 バイトなら、アプリが開くときに元ファイルを切り詰めていないか調べます。ファイルシステムが復旧しても書き込みは途中かもしれません。
excerpt: Forge1 のデータ領域をマウントできても設定が 0 バイトなら、アプリが開くときに元ファイルを切り詰めていないか調べます。ファイルシステムが復旧しても書き込みは途中かもしれません。
translation_key: linux-atomic-config-fsync-rename-forge1
slug: linux-atomic-config-fsync-rename-forge1
lang: ja
date: '2026-12-14'
author: ArmSoM Editorial
category: storage
products:
- Forge1
tags:
- Forge1
- Linux
- fsync
image: /assets/fae-engineering-20261214/linux-atomic-config-fsync-rename-forge1-en.webp
social_image: /assets/fae-engineering-20261214/linux-atomic-config-fsync-rename-forge1-en.webp
social_image_alt: データ同期、名前の置換、親の同期で確定する内容は異なります。
---

## マウント障害と内容の異常を分ける

テスト用コピーで書き込み結果、起動ログ、ファイルサイズを保存します。設定先が永続領域、一時領域、起動時に初期化される上位層のどれか確認します。媒体の I/O エラーがあればデータ保全を優先します。

## 新しい内容が整うまで元を残す

Python 例は作業ディレクトリのデモファイルを使います。書き手は一つとし、同じ場所に一時ファイルを作り、アプリのバッファを出力してファイルを同期します。同じファイルシステム内で名前を原子的に置き換え、親ディレクトリの同期後に成功を返します。

```python
import json
import os
from pathlib import Path
from tempfile import NamedTemporaryFile

def save_config(target, settings):
    tmp = None
    try:
        with NamedTemporaryFile(
            mode="w", encoding="utf-8", dir=target.parent, delete=False
        ) as f:
            tmp = Path(f.name)
            json.dump(settings, f, ensure_ascii=False, allow_nan=False)
            f.flush()
            os.fsync(f.fileno())
        os.replace(tmp, target)
        tmp = None
        fd = os.open(target.parent, os.O_RDONLY | os.O_DIRECTORY)
        try:
            os.fsync(fd)
        finally:
            os.close(fd)
    finally:
        if tmp is not None:
            tmp.unlink(missing_ok=True)

save_config(Path("demo-settings.json"), {"revision": 2})
```

![データ同期、名前の置換、親の同期で確定する内容は異なります。](/assets/fae-engineering-20261214/linux-atomic-config-fsync-rename-forge1-en.webp)

*データ同期、名前の置換、親の同期で確定する内容は異なります。*

## 三つの時点で確認する

専用ディレクトリで置換前にプロセスを止め、旧版を読めるか調べます。置換後は名前で開き直して版を確認します。親の同期に失敗しても名前は変わっている可能性があるため、失敗を記録して状態を確認します。プロセス停止と電源断は異なります。

別プロセスで旧ファイルを開いたまま版を 2 から 3 に変えます。既存の読み手には 2、開き直した側には 3 が見える場合があります。常駐サービスには再読込通知を送り、開き直して検証させます。

**システム設定にもそのまま使える？**

一時ファイルの権限、所有者、ラベル、同時書き込み、開いたままの読み手に対応し、復旧可能なテスト媒体で停電時の動作を確かめます。

## 技術資料と関連記事

- Rockchip 文件系统 FAQ V1.2.0 · RK-PC-YF-025 · p. 4–6, 8–10
- [ArmSoM Forge1](https://www.armsom.org/product-page/forge1) · [Forge1 ハードウェア資料](https://docs.armsom.org/armsom-forge1)
- [Rockchipパワー損失保護:eMMC / UFS、PMICの閾値とリセットガイドを完了](/ja/articles/098-rockchip-power-loss-protection/)
- [fsync(2)](https://manpages.debian.org/trixie/manpages-dev/fsync.2.en.html)
- [rename(2)](https://manpages.debian.org/trixie/manpages-dev/rename.2.en.html)
