---
title: Radxa のシリアルログが文字化けするときの速度・電圧・コンソールの切り分け
description: 連続した文字が表示される場合は、ホストが何らかの信号を受信したことを意味しますが、UART が正しく接続されているかどうかを証明することはできません。
excerpt: 連続した文字が表示される場合は、ホストが何らかの信号を受信したことを意味しますが、UART が正しく接続されているかどうかを証明することはできません。 ROCK 5B または ArmSoM デバッグ ポートを使用する前に、対応するバージョンのドキュメントでピン、ロジック レベル、推奨ボー レートを確認してください。一般的なシリアル ポートのデフォルトは、現在のボードおよび起動フェーズには適用できない場合があります。
translation_key: radxa-debug-uart-garbled-text
slug: radxa-debug-uart-garbled-text
lang: ja
date: '2026-12-03'
author: ArmSoM
category: interfaces
products:
- Sige7
tags:
- Radxa
- Sige7
- RK3588
image: /assets/rk3588/sige7.webp
---

ROCK 5B または ArmSoM デバッグ ポートを使用する前に、対応するバージョンのドキュメントでピン、ロジック レベル、推奨ボー レートを確認してください。一般的なシリアル ポートのデフォルトは、現在のボードおよび起動フェーズには適用できない場合があります。

## 最小限の接続を確立します

適切な論理レベルの USB - TTL アダプターを使用して、アース線と受信パスを接続します。まずボードの出力を観察し、ドキュメントに従って TX と RX の方向を確認します。ボードエンドに独立して電力が供給される場合、アダプタの電源ピンを任意に並列接続しないでください。従来の RS-232 レベルは、TTL デバッグ ポートに直接接続できません。

## 文字化けが発生する段階を比較してみる

電源オンから録画を開始します。初期ブートは読み取れるが、Linux フェーズが文字化けしているかサイレントである場合は、カーネル コンソール設定と現在の端末パラメータをそれぞれ確認してください。プロセス全体が文字化けしている場合は、短い行を変更し、既知の利用可能なアダプターと比較して、アダプターがターゲット速度をサポートしていることを確認します。

## 信頼できる保守記録を確立する

初めて表示される読み取り可能な識別情報、端子パラメータ、配線写真、基板リビジョン番号を保存します。後で実際の起動障害が発生した場合、保守担当者はまず通信リンクを再現し、次にソフトウェアの問題を特定できます。

## シリアルポート現象のシャントテーブル

| 観察してください | 次のチェック |
| --- | --- |
| プロセス全体に文字はありません | ピンの方向、接地、レベル、電源 |
| 電源投入後連続文字化けが発生する | ポート、レベル、レート |
| 早めに読めて、後で静かに | カーネルコンソールと引き継ぎフェーズ |
| ログを表示できますが、送信できません。 | ホスト TX およびボードエンド RX ループ |

## ボードの技術資料

![ArmSoM Sige7](/assets/rk3588/sige7.webp)

- [ArmSoM Sige7 · ハードウェアとインターフェースの手引き](https://docs.armsom.org/ja/armsom-sige7) · [Sige7 · 製品ページ](https://www.armsom.org/sige7)
- [Radxa ROCK 5B シリーズ ハードウェア インターフェイス](https://docs.radxa.com/en/rock5/rock5b/hardware-design/hardware-interface)
- [Radxa ROCK 5B シリーズの説明](https://docs.radxa.com/en/rock5/rock5b/getting-started/introduction)

## 関連する記事

- [Rockchip が起動ロゴで止まったときシリアルログから停止段階を特定する](/ja/articles/rockchip-bootchain-stage-evidence/)
- [Radxa ROCK 5B が SD から起動しないときの Maskrom と Loader の見分け方](/ja/articles/radxa-maskrom-loader-enumeration/)
