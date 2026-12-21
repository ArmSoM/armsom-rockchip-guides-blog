---
title: RK3588 はどの UEFI エントリーから起動したか。BootCurrent で EFI パーティションを特定する
description: UEFI で起動した Linux から GPT の識別子とローダーのパスを照合する。
excerpt: UEFI で起動した Linux から GPT の識別子とローダーのパスを照合する。
translation_key: rk3588-uefi-bootcurrent-entry
slug: rk3588-uefi-bootcurrent-entry
lang: ja
date: '2026-12-08'
author: ArmSoM Editorial
category: linux
products: []
tags:
- RK3588
- UEFI
- GPT
image: /assets/engineering-notes-20261208/rk3588-uefi-bootcurrent-entry.webp
social_image: /assets/engineering-notes-20261208/rk3588-uefi-bootcurrent-entry-share.webp
social_image_alt: BootCurrent の項目から GPT 識別子を使って EFI パーティションをたどる流れ
---

eMMC と NVMe を同時に接続した環境では、起動できたという事実だけでは選択された項目は分かりません。ファームウェア変数を読んでディスクと突き合わせます。ルートファイルシステムの場所は別に記録します。

## 今回の選択を読む

/sys/firmware/efi の存在を確認して efibootmgr -v を実行します。BootCurrent は今回の項目、BootOrder は通常の試行順です。一度限りの BootNext は起動後に消えていることがあります。

```bash
test -d /sys/firmware/efi && efibootmgr -v
lsblk -o NAME,PARTUUID,FSTYPE,MOUNTPOINTS
```

![BootCurrent の項目から GPT 識別子を使って EFI パーティションをたどる流れ](/assets/engineering-notes-20261208/rk3588-uefi-bootcurrent-entry.webp)

## ディスクの識別子を照合する

BootCurrent が 0004、BootOrder が 0001,0004 なら Boot0004 を調べます。HD(...,GPT,...)/File(...) の GPT 識別子を lsblk の PARTUUID と比較し、ローダー名を控えます。ファイルシステムの UUID とは別の値です。

同じディスクイメージを複製した 2 台では PARTUUID が重複する場合があります。コントローラーのパス、物理スロット、ドライブのシリアル番号で見分け、重複を記録します。

## 確認できた範囲を記録する

時刻、エントリー番号、パーティション、EFI ファイルを保存します。メーカー固有のパスではパーティションを特定できない場合があります。EFI ローダーの場所だけでは、初期ファームウェアや起動後のルート領域は特定できません。

## 技術資料と関連記事

- [efibootmgr · UEFI Boot Manager](https://github.com/rhboot/efibootmgr)
- [Rockchip UEFI開発者ガイド](/ja/articles/207-rockchip-uefi/)
