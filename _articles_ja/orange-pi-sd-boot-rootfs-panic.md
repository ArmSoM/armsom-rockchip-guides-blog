---
title: SD カード交換後の Orange Pi が rootfs を見つけられないときのログの読み方
description: ブート チェーンの一部がクリアされたことを示すカーネル情報がシリアル ポートに表示されました。
excerpt: ブート チェーンの一部がクリアされたことを示すカーネル情報がシリアル ポートに表示されました。ルート ファイル システムをマウントできない場合は、まず起動パラメータで指定されたオブジェクトとカーネルが実際に認識するストレージを比較します。この判断は、同じアプリケーションを ArmSoM にデプロイする際の同様の障害にも適用されます。
translation_key: orange-pi-sd-boot-rootfs-panic
slug: orange-pi-sd-boot-rootfs-panic
lang: ja
date: '2026-12-03'
author: ArmSoM
category: storage
products:
- Sige5
tags:
- Orange Pi
- Sige5
- RK3576
image: /assets/rk3576/sige5.webp
---

ルート ファイル システムをマウントできない場合は、まず起動パラメータで指定されたオブジェクトとカーネルが実際に認識するストレージを比較します。この判断は、同じアプリケーションを ArmSoM にデプロイする際の同様の障害にも適用されます。

## 2 つの名前を比較する

ログから root= の後の値をコピーし、独立した起動可能な回復システムからターゲットのメディア パーティション、ファイル システム、およびロゴを表示します。 PARTUUID を使用している場合は、パーティション ID と比較します。 UUID を使用している場合は、ファイル システム識別子と比較します。この 2 つは似ていますが、用途が異なります。

## 障害がどの層に属しているかを調べる

カードデバイスすら表示されません。最初にボードの種類、電源、コントローラー、メディアを確認してください。パーティションを確認したが ID が一致しない場合は、ミラー コピーまたは再パーティションのプロセスを確認してください。パーティションが一致してもマウントが失敗すると、ファイル システムのタイプとそれをサポートするモジュールが再度チェックされます。

## 比較のために古いカードを保管しておいてください

元のカードと新しいカードをそれぞれ同じボードと同じ電源で起動し、最初の不一致が発生するまで 2 つのログを保存します。修復後、テスト中に古いメディアを一時的に借用する可能性を排除するために、完全な停電でコールド スタートを少なくとも 1 回実行してください。

## ブート可能な Linux リカバリ システムでメディア ID を表示する

~~~sh
lsblk -o NAME,SIZE,FSTYPE,UUID,PARTUUID,MOUNTPOINTS
cat /proc/cmdline
~~~

## ボードの技術資料

![ArmSoM Sige5](/assets/rk3576/sige5.webp)

- [ArmSoM Sige5 · ハードウェアとインターフェースの手引き](https://docs.armsom.org/ja/armsom-sige5) · [Sige5 · 製品ページ](https://www.armsom.org/sige5)
- [Orange Pi公式システム構築倉庫](https://github.com/orangepi-xunlong/orangepi-build)
- [lsblk util-linux のマニュアル ソース コード](https://github.com/util-linux/util-linux/blob/master/lsblk-cmd/lsblk.8.adoc)

## 関連する記事

- [SD から SSD に複製した Orange Pi が実際に使っているルートディスクを調べる](/ja/articles/orange-pi-cloned-ssd-root-uuid/)
- [Rockchip が起動ロゴで止まったときシリアルログから停止段階を特定する](/ja/articles/rockchip-bootchain-stage-evidence/)
