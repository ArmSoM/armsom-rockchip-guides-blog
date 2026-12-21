---
title: RK3576 の UFS で Vendor Storage の値が電源断後に戻る原因
description: UFS 搭載の RK3576 カスタム基板では、書き込み直後に RAM の値を読み返している場合があります。コールドブートを挟んで同じ項目を比較します。
excerpt: UFS 搭載の RK3576 カスタム基板では、書き込み直後に RAM の値を読み返している場合があります。コールドブートを挟んで同じ項目を比較します。
translation_key: rk3576-ufs-vendor-storage-cold-boot
slug: rk3576-ufs-vendor-storage-cold-boot
lang: ja
date: '2026-12-15'
author: ArmSoM Editorial
category: storage
products:
- CM5
- Sige5
tags:
- RK3576
- UFS
- Vendor Storage
image: /assets/fae-engineering-20261215/rk3576-ufs-vendor-storage-cold-boot-en.webp
social_image: /assets/fae-engineering-20261215/rk3576-ufs-vendor-storage-cold-boot-en.webp
social_image_alt: 実行中に見えた B が再起動後の最初の読み取りで A に戻る例です。
---

## データの経路を確認する

Rockchip の Linux 6.1 向け `ram-vendor-storage` の例では、U-Boot が UFS の記録を予約メモリにコピーし、ドライバーはそこから読みます。デバイスツリーとドライバーの版を照合します。CM5 や Sige5 の搭載ストレージは構成ごとに確認してください。

## 二つの値で試験する

評価用基板でプロジェクトに割り当てた空き項目を使い、元の値 A を控えます。試験対象の経路で B を書き、戻り値と直後の読出値を記録します。正常終了して電源を切り、再投入後はアプリの同期前に読みます。以下は想定例です。

```text
Boot 1   UFS → RAM     read = A
         RAM ← B       read = B
Boot 2   UFS → RAM     read = A
```

![実行中に見えた B が再起動後の最初の読み取りで A に戻る例です。](/assets/fae-engineering-20261215/rk3576-ufs-vendor-storage-cold-boot-en.webp)

*実行中に見えた B が再起動後の最初の読み取りで A に戻る例です。*

## A に戻った場合の確認

資料のカーネル側の書き込みはメモリだけを更新します。BSP のユーザー空間の保存処理を経由して再試験し、起動スクリプトによる初期化も調べます。終了時は元の値に戻します。

逆に電源再投入直後は B でアプリ起動後に A に戻るなら、設定同期の履歴を先に確認します。

**sdd を直接指定できますか？**

例の論理ユニットは四つで構成を変更できます。デバイス名だけで判断せず、シリアル番号、アドレス、鍵には触れないでください。

## 技術資料と関連記事

- Rockchip · UFS V1.3.0 · RK-KF-YF-C15 · p. 5–6
- [ArmSoM CM5](https://www.armsom.org/cm5) · [CM5 ハードウェア資料](https://docs.armsom.org/armsom-cm5)
- [ArmSoM Sige5](https://www.armsom.org/sige5) · [Sige5 ハードウェア資料](https://docs.armsom.org/armsom-sige5)
- [完全なRockchipRK3576 UFSガイド:DTS、LUNs、ベンダーストレージとデバッグ](/ja/articles/106-rockchip-ufs/)
