---
title: RK3568 で SATA ディスクを 4 台認識しても読み出しが 4 倍にならない理由
description: ポートマルチプライヤーの先にある 4 台が、上流の SATA 1 本を共有する場合があります。FIS ベースの切り替え機能 FBS を調整する前に配線を確認します。
excerpt: ポートマルチプライヤーの先にある 4 台が、上流の SATA 1 本を共有する場合があります。FIS ベースの切り替え機能 FBS を調整する前に配線を確認します。
translation_key: rk3568-sata-multiplier-fbs-throughput
slug: rk3568-sata-multiplier-fbs-throughput
lang: ja
date: '2026-12-15'
author: ArmSoM Editorial
category: storage
products:
- Sige3
tags:
- RK3568
- SATA
- FBS
image: /assets/fae-engineering-20261215/rk3568-sata-multiplier-fbs-throughput-en.webp
social_image: /assets/fae-engineering-20261215/rk3568-sata-multiplier-fbs-throughput-en.webp
social_image_alt: 並列時の同一区間を合計します。個別ピークの合計は参考値です。
---

## コントローラーを特定する

回路図でホストから分岐チップを経て各ディスクまでたどり、転送方式とリンク速度を確認します。USB ブリッジや別の PCIe コントローラーなら構成が変わります。Sige3 の M.2 に SATA SSD は接続できません。

## 同じ時間で比較する

同じサイズのファイルを個別に読み、続いて一斉に読みます。ブロック長、直接読み出し、時間をそろえ、各台の速度、遅延、リセットを記録します。単独で各 200 MB/s、並列で各 125 MB/s なら合計は 500 MB/s です。

```bash
lsblk -d -o NAME,TRAN,MODEL
dmesg | grep -Ei 'ahci|pmp|fbs|sata link|reset'
```

![並列時の同一区間を合計します。個別ピークの合計は参考値です。](/assets/fae-engineering-20261215/rk3568-sata-multiplier-fbs-throughput-en.webp)

*並列時の同一区間を合計します。個別ピークの合計は参考値です。*

## 結果から次の試験を選ぶ

全台が同程度で合計が頭打ちなら共有経路と FBS を調べます。RK356X の例では 4.19 と 5.10 はドライバーとデバイスツリー、6.1 は U-Boot も確認します。1 台だけ遅ければ差し替えて、症状がディスクに追従するか見ます。

200、150、140、10 MB/s でも合計は 500 MB/s です。この分布ならまず 4 台目の経路を調べます。

**FBS で上流も 4 本になりますか？**

コマンドの割り当ては改善できますが、上流は共通です。リセットが続くときは電源、ケーブル、リセット信号から調べます。

## 技術資料と関連記事

- Rockchip · Linux SATA V2.4.0 · RK-KF-YF-148 · p. 3–5, 9–10
- [ArmSoM Sige3](https://www.armsom.org/sige3) · [Sige3 ハードウェア資料](https://docs.armsom.org/armsom-sige3)
- [完全なRockchipLinux SATA開発者ガイド: DTS、Uボット、レート制限とFBS](/ja/articles/104-rockchip-sata/)
- [Linux · libATA](https://docs.kernel.org/driver-api/libata.html)
