---
title: Radxa ROCK 5B が SD から起動しないときの Maskrom と Loader の見分け方
description: リカバリ モードは、ホストとブート チェーンの通信に使用されます。
excerpt: リカバリ モードは、ホストとブート チェーンの通信に使用されます。 Maskrom と Loader は異なる段階にあり、ホスト ツールのステータスは「ボードのライトが点灯している」よりも判断力が高くなります。自分の ROCK 5B を扱うときは、正式な回復プロセスを選択する前に、現在の状況と保持したいデータを記録してください。
translation_key: radxa-maskrom-loader-enumeration
slug: radxa-maskrom-loader-enumeration
lang: ja
date: '2026-12-03'
author: ArmSoM
category: development
products:
- Sige7
tags:
- Radxa
- Sige7
- RK3588
image: /assets/rk3588/sige7.webp
---

Maskrom と Loader は異なる段階にあり、ホスト ツールのステータスは「ボードのライトが点灯している」よりも判断力が高くなります。自分の ROCK 5B を扱うときは、正式な回復プロセスを選択する前に、現在の状況と保持したいデータを記録してください。

## 最初に読み取り専用の識別を実行します

ボードマニュアルに従い、データポート、データ送信可能な回線、電源シーケンス、対応ボタンを確認してください。ホストデバイスのリストと公式ツールによって報告されるステータスを観察し、ストレージへの書き込みを急いでしないでください。ホストがデバイスをまったく認識しない場合は、まずポート、ケーブル、接続順序、およびホスト ドライバーを確認してください。

## 観察を使用して次のステップを区別する

ホストがローダーを認識しました。これは通常、通信可能なローダーが存在することを意味します。 Maskrom に参入するということは、より早い段階にあることを意味し、ターゲットのチップとボードに一致するコンポーネントを搭載する必要があります。運用前に、リカバリメディアとビジネスメディアを明確に区別して保管する必要があります。

## 判断基準をワークステーションに残す

ボード上のシルク スクリーン、使用したデータ ポートの写真、ホスト ツールのバージョン、識別ステータスを記録します。他の Rockchip デバイスでも同じ記録シートを保持し、デバッグ操作が汎用キー シーケンスに固定化されるのを避けるために、入力方法とファイルについては各ボードの公式指示を使用してください。

## ボードの技術資料

![ArmSoM Sige7](/assets/rk3588/sige7.webp)

- [ArmSoM Sige7 · ハードウェアとインターフェースの手引き](https://docs.armsom.org/ja/armsom-sige7) · [Sige7 · 製品ページ](https://www.armsom.org/sige7)
- [Radxa ROCK 5B 公式マスククロム回復手順](https://docs.radxa.com/en/rock5/rock5b/low-level-dev/install-os/rkdevtool_maskrom)
- [Rockchip ブート ファームウェアとツール](https://github.com/rockchip-linux/rkbin)

## 関連する記事

- [Rockchip が起動ロゴで止まったときシリアルログから停止段階を特定する](/ja/articles/rockchip-bootchain-stage-evidence/)
- [Radxa のシリアルログが文字化けするときの速度・電圧・コンソールの切り分け](/ja/articles/radxa-debug-uart-garbled-text/)
