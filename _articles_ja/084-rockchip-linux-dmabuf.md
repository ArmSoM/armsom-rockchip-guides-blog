---
title: 'Rockchip Linux DMA-BUF: メモリ リーク、IOVA、ピーク使用量のデバッグ'
description: 完全なRK3588 Linux 5.10 DMA-BUFのデバッファマクロ、procfsおよび源のビデオ プレーバックの記憶およびピークの例。
translation_key: 084-rockchip-linux-dmabuf
slug: 084-rockchip-linux-dmabuf
lang: ja
date: '2026-10-20'
author: ArmSoM 編集部 · Rockchip 資料に基づく
category: linux
products: []
tags:
- ArmSoM
- Rockchip
- DMA-BUF
keywords: ArmSoM Rockchip Linux linux dmabuf
excerpt: 完全なRK3588 Linux 5.10 DMA-BUFのデバッファマクロ、procfsおよび源のビデオ プレーバックの記憶およびピークの例。
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

# Rockchip Linux DMA-BUF: メモリ リーク、IOVA、ピーク使用量のデバッグ

## ArmSoM の適用性とソース {#armsom-applicability-and-source}

プラットフォームのリファレンスは、中国語V1.0.0から翻訳されたArmSoMを適応させます。 ソーススコープ:RK3588、Linux 5.10。 英語PDFが供給されていません。英語、ロシア語、ドイツ語は完全に中国ソースを翻訳します。 ドイツは、英語の記事のイメージURLを再利用します。 特定のArmSoMボード、SDK/BSPまたはドライバーの組み合わせが確認またはハードウェアテストされています。 実際のSOC、ボードメモリレイアウト、SDK/BSP、カーネル構成、およびドライバ実装をチェックしてください。 ソースコードは、ArmSoMの動作確認やドライバの動作確認や、ArmMの動作確認やテストは行われません。

[編集メモ](/docs/rockchip-linux-dmabuf/EDITORIAL-NOTES.md) · [ArmSoM ドキュメント](https://docs.armsom.org/) · [Rockchip Linux](https://github.com/rockchip-linux)

このソースでは、メモリ リーク、データ フロー エラー、メモリ マッピングの失敗に対する DMA-BUF のデバッグについて説明します。情報源には技術的な数字はありません。どれも発明されていません。

| ソースSoC | ソースカーネル |
| --- | --- |
| RK3588 | Linux 5.10 |

<!-- Source CN PDF p.4, unit 0 -->

## 1. . 導入事例 {#1-introduction}

<!-- Source CN PDF p.4, unit 1 -->

DMABUF は、マルチメディア デバイス間でメモリを共有するためのバッファ構造です。デバイスは、DMABUF ファイル記述子を通じてプロセス間でメモリを共有でき、ゼロコピーを使用してパフォーマンスを向上し、非同期アクセスを使用してモジュール間の結合を軽減できます。

<!-- Source CN PDF p.4, unit 2 -->

## 2. . DMABUFデバッグ用のLinux変更 {#2-linux-changes-for-dmabuf-debugging}

<!-- Source CN PDF p.4, unit 3 -->

### 2.1 DMABUF_DEBUG {#21-dmabuf_debug}

<!-- Source CN PDF p.4, unit 4 -->

ソースBSPは、Linux-5.10からDMABUFデバッグをサポートしています。 `arch/arm64/configs/rockchip_defconfig` で有効化:

<!-- Source CN PDF p.4, unit 5 -->

```text
CONFIG_DMABUF_DEBUG=y
```

<!-- Source CN PDF p.4, unit 6 -->

このマクロを有効にすると、各 DMABUF は pid+taskname から形成されたデフォルト名を 16 文字に限定します。 事例:

<!-- Source CN PDF p.4, unit 7 -->

```text
416-allocator@4.
```

<!-- Source CN PDF p.4, unit 8 -->

### 2.2 DMABUF_PROCFS {#22-dmabuf_procfs}

<!-- Source CN PDF p.4, unit 9 -->

ソースBSPは、Linux-5.10からDMABUFのprocfsをサポートしています。 `arch/arm64/configs/rockchip_defconfig` で有効化:

<!-- Source CN PDF p.4, unit 10 -->

```text
CONFIG_RK_DMABUF_PROCFS=y
```

<!-- Source CN PDF p.4, unit 11 -->

これにより、`/proc/` の下に次のデバッグ ノードを持つ `rk_dmabuf` 子ノードが作成されます。以下のコメントは中国の情報源からのものです。

<!-- Source CN PDF p.4, unit 12 -->

```text
dev # 显示所有DMABUF已经attach的device
sgt # 显示所有DMABUF的ScatterListTable，显示其IOVA
size # 显示所有DMABUF的total size
peak # 显示所有DMABUF的total size的峰值
```

ノードの意味: dev は接続されているデバイスをリストします。 sgt は ScatterListTable と IOVA を示します。 size は合計サイズを報告します。ピークはその最大値を報告します。

<!-- Source CN PDF p.4, unit 13 -->

### 2.3 DMABUF_DEBUG_ADVANCED {#23-dmabuf_debug_advanced}

<!-- Source CN PDF p.4, unit 14 -->

DMABUF は、サブフェチュアを dMABUF メモリの物理的なアドレスを取得しています。 `arch/arm64/configs/rockchip_defconfig` で有効化:

<!-- Source CN PDF p.4, unit 15 -->

```text
CONFIG_DMABUF_DEBUG_ADVANCED=y
```

<!-- Source CN PDF p.5, unit 16 -->

このマクロを有効にすると、すべての DMABUF が偽のデバイスを介して接続/マッピングされ、その sgt を取得します。これは、`/proc/rk_dmabuf_sgt` がすべての DMABUF IOVA を表示するのに役立ちます。パスは文字通りソースから保持されます。実行中の BSP に対して検証します。

<!-- Source CN PDF p.5, unit 17 -->

## 3. . 質問と回答 {#3-questions-and-answers}

<!-- Source CN PDF p.5, unit 18 -->

### 3.1 RK3588ビデオ再生:DMABUFメモリリーク? {#31-rk3588-video-playback-dmabuf-memory-leak}

<!-- Source CN PDF p.5, unit 19 -->

デバッグ マクロを有効にし、メイン画面に入るときにメモリを検査します。

<!-- Source CN PDF p.5, unit 20 -->

```text
console:/ # cat /proc/rk_dmabuf/size
Total: 65552 KiB
```

<!-- Source CN PDF p.5, unit 21 -->

ビデオを再生し、再生を終了し、再生履歴をクリアしてメイン画面に戻ります。

<!-- Source CN PDF p.5, unit 22 -->

```text
console:/ # cat /proc/rk_dmabuf/size
Total: 83948 KiB
```

<!-- Source CN PDF p.5, unit 23 -->

### 3.2 RK3588ビデオ再生中にDMABUFメモリをピーク? {#32-peak-dmabuf-memory-during-rk3588-video-playback}

<!-- Source CN PDF p.5, unit 24 -->

mpp デバッグ ノードを使用して、ビデオ再生に使用される合計 DMABUF メモリを検査します。

<!-- Source CN PDF p.5, unit 25 -->

```text
console:/ # cat /proc/mpp_service/sessions-summary
fdc38100.rkvdec-core Total: 699760 KiB
```

<!-- Source CN PDF p.5, unit 26 -->

DMABUF デバッグ ノードを使用して、ピーク メモリを検査します。

<!-- Source CN PDF p.5, unit 27 -->

```text
console:/ # cat /proc/rk_dmabuf/peak
Peak: 1544 MiB
```

<!-- Source CN PDF p.5, unit 28 -->

ピークをゼロにリセットし、再度観察します。

<!-- Source CN PDF p.5, unit 29 -->

```text
console:/ # echo 0 > /proc/rk_dmabuf/peak
```

{% endraw %}
