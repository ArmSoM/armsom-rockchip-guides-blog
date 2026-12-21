---
title: Radxa ROCK 5B の PoE 給電でスイッチ・受電モジュール・負荷を合わせる
description: イーサネット インターフェイスがあるからといって、ネットワーク ケーブルを接続すればボード全体に電力を供給できるわけではありません。
excerpt: イーサネット インターフェイスがあるからといって、ネットワーク ケーブルを接続すればボード全体に電力を供給できるわけではありません。正式にサポートされている PoE アクセサリを選択する場合は、ボード番号、受電モジュール、スイッチの電源供給能力、およびアクセサリの取り付け位置を確認する必要があります。 ArmSoM ソリューションに切り替える場合は、外部スプリッタまたは他の電源設計が必要かどうかを個別に検証する必要もあります。
translation_key: radxa-rock5b-poe-supply-chain
slug: radxa-rock5b-poe-supply-chain
lang: ja
date: '2026-12-03'
author: ArmSoM
category: power
products:
- Sige7
tags:
- Radxa
- Sige7
- RK3588
image: /assets/rk3588/sige7.webp
---

正式にサポートされている PoE アクセサリを選択する場合は、ボード番号、受電モジュール、スイッチの電源供給能力、およびアクセサリの取り付け位置を確認する必要があります。 ArmSoM ソリューションに切り替える場合は、外部スプリッタまたは他の電源設計が必要かどうかを個別に検証する必要もあります。

## まず電気がどこから来ているか確認してください

接続図で、電源供給端、ネットワーク ケーブル、受電端、およびオンボード電源入力にマークを付けます。両端で使用される規格、電圧出力、電力バジェット、およびコネクタの定義を確認してください。ボードのドキュメントで確認しない限り、スイッチ電源を通常のピン ヘッダーに直接接続することはできません。

## デスクトップの無負荷ではなくピーク値に基づく選択

SSD ブート、USB 周辺機器、ファン、プロセッサ負荷をテスト条件に重ね合わせ、最終的なネットワーク ケーブルと最終的なスイッチで検証します。複数の端末を同時に起動する場合は、スイッチ全体の総電力供給量を確認する必要があります。単一ポートにマージンがあることは、完全な構成にマージンがあることを意味するわけではありません。

## メンテナンス方法を確認する

スイッチが再起動され、ポートが復元された後にデバイスが自動的に起動するかどうか、およびローカル キャッシュを読み取ってネットワークに再接続できるかどうかをテストします。電源装置の部品番号と検証済みのスイッチ構成を記録して、現場担当者が独自に部品を交換できるようにします。

## ボードの技術資料

![ArmSoM Sige7](/assets/rk3588/sige7.webp)

- [ArmSoM Sige7 · ハードウェアとインターフェースの手引き](https://docs.armsom.org/ja/armsom-sige7) · [Sige7 · 製品ページ](https://www.armsom.org/sige7)
- [Radxa ROCK 5B シリーズ ハードウェア インターフェイス](https://docs.radxa.com/en/rock5/rock5b/hardware-design/hardware-interface)
- [Radxa ROCK 5B 電源説明書](https://docs.radxa.com/en/rock5/rock5b/getting-started/power-supply)

## 関連する記事

- [高出力 USB-C 充電器でも Orange Pi が電力不足になる理由](/ja/articles/orange-pi-type-c-power-budget/)
- [NanoPi サーバーの安全なシャットダウンに必要な UPS 稼働時間を見積もる](/ja/articles/nanopi-ups-safe-shutdown-budget/)
