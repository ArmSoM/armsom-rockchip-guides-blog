---
title: RockchipRK3588 Linuxのパフォーマンステストレポート
description: RockchipRK3588 Linuxのパフォーマンステストレポート — V1.0.0; RK3588 EVB1
excerpt: RockchipRK3588 Linuxのパフォーマンステストレポート
translation_key: 212-rockchip-rk3588-linux-performance
slug: 212-rockchip-rk3588-linux-performance
lang: ja
date: '2026-10-26'
author: ArmSoM 編集部 · Rockchip 資料に基づく
category: linux
products: []
tags:
- ArmSoM
- Rockchip
- RK3588
- Linux
- ベンチマーク
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

# RockchipRK3588 Linuxのパフォーマンステストレポート

ArmSoMプラットフォームリファレンスは、RockchipソースV1.0.0(RK-CS-YF-922)の完全な技術的なコンテンツを保存します。 源のテストのプラットホームはArmSoM板ではない`BoardConfig-rk3588-evb1-lp4-v10.mk`の板構成RK3588-EVB1-LP4-V10です。 以下に示すすべてのスコアは、ArmSoMテストではなく、他のボードの保証である歴史上のソース測定です。 実際のボード、SDK/BSP、カーネル、冷却、パワー、メモリを別々にマッチさせます。 ソースはカーネルやSDKのバージョンを指定していません。ハードウェアの検証は行いません。

ソースは、一般的なLinuxのパフォーマンスツールからRK3588ベースライン測定を提供し、チップ性能の診断、性能の問題を評価するのに役立ちます。 ツールには、SPEC 2006、Unixbench、Glmark2、ストリームが含まれます。 中国語のディレクトリにのみ供給されます。英語PDFのペアリングはありません。 英語では、ロシア語とドイツ語が翻訳されたソースの翻訳を完成させます。 技術的な数字は含まず、全てのデータテーブルは編集可能です。

## 1. . 環境設定をテストする {#1-test-environment-configuration}

### 1.1 ハードウェア環境 {#11-hardware-environment}

| 設定 | 説明 |
| --- | --- |
| マザーボード | RK3588-EVB1-LP4-V10 |
| CPU | RK3588;4xA76-Based@2.4GHz;4xA55@1.8GHz |
| GPU | RK3588;4中心Mali-G610 1000MHz |
| RAM | 8G LPDDR4X 2112MHz 16bit*4Channel |
| ROM | eMMC HS400 32GB |
| OS | デビアン11 |

### 1.2 ソフトウェア環境 {#12-software-environment}

パフォーマンステストでは、CPUとGPUをパフォーマンスモードに設定します。 これらは、ソースコマンドです。ラップされたGPUリダイレクトパスは1つのコマンドに復元されています。 実際のBSPノードを検証する前に、これらのパスは、すべてのボードに存在すると仮定しません。

```sh
echo performance > /sys/devices/system/cpu/cpufreq/policy0/scaling_governor
echo performance > /sys/devices/system/cpu/cpufreq/policy4/scaling_governor
echo performance > /sys/devices/system/cpu/cpufreq/policy6/scaling_governor

echo performance > /sys/devices/platform/fb000000.gpu/devfreq/fb000000.gpu/governor
```

モードを設定した後、現在の CPU と GPU の周波数を以下のように読みます。

```sh
cat /sys/devices/system/cpu/cpufreq/policy0/cpuinfo_cur_freq
cat /sys/devices/system/cpu/cpufreq/policy4/cpuinfo_cur_freq
cat /sys/devices/system/cpu/cpufreq/policy6/cpuinfo_cur_freq

cat /sys/devices/platform/fb000000.gpu/devfreq/fb000000.gpu/cur_freq
```

## 2. . 試験スイート {#2-test-suites}

### 2.1 SPEC 2006年 {#21-spec-2006}

CPU整数と浮動小数点のパフォーマンスをテストします。 ツールバージョン: SPEC 2006 V1.01. ソース結果は続きます。

| 試験結果 | スコア |
| --- | --- |
| シングルコア整数ベース | 25.5 |
| シングルコアフローティングポイントベース | 29.9 |
| マルチコア(8コア)整数ベース | 86.9 |
| マルチコア(8コア)フローティングポイントベース | 84.6 |

### 2.2 ユニックスベンチ {#22-unixbench}

システムコール、読み書き、プロセス、グラフィックス、2D、3D、パイプ、算術、Cライブラリ、その他のシステムベンチマークをテストします。 ソースは、`Unixbenc V5.1.3`(hを従う)としてバージョンを記述します。このスペルはトレーサビリティのために保持されます。

| 試験結果 | スコア |
| --- | --- |
| シングルコア | 1273.7 |
| マルチコア(8コア) | 3662.2 |

### 2.3 グラマー2 {#23-glmark2}

GPU OpenGL 2.0 と ES 2.0 のパフォーマンスをテストします。 ツールバージョン: glmark2 2021.02.

#### X11 {#x11}

| 試験結果 | スコア |
| --- | --- |
| `glmark2-es2 --off-screen` | 3639 |
| `glmark2-es2` | 1376 |
| `glmark2-es2 --fullscreen` | 622 |

#### ウェイランド {#wayland}

| 試験結果 | スコア |
| --- | --- |
| `glmark2-es2-wayland --off-screen` | 3680 |
| `glmark2-es2-wayland` | 2670 |
| `glmark2-es2-wayland --fullscreen` | 1258 |

### 2.4 ストリーム {#24-stream}

メモリのコピー、スケール、追加、トライアドのパフォーマンスをテストします。 ツールバージョン: `stream1.0 V5.10`、ソースの表記を保持します。

| 試験結果 | 単一スレッド (MB/s) | 複数スレッド (MB/s) |
| --- | --- | --- |
| コピー | 17912.8 | 20481.3 |
| スケール | 17982.8 | 20473.4 |
| 追加 | 17079.8 | 18205.1 |
| トライアド | 17021.3 | 18126.3 |

## 適応とソースのメモ {#adaptation-and-source-notes}

ソースオムツは、SPECの呼び出しパラメータ、冷却条件、およびストリームコンパイラオプションを完了します。すべてのテストを再現するのは不十分です。 パッケージのバージョンとスコアは、履歴レコードとして保存されます。

[ArmSoM Docs](https://docs.armsom.org/)

{% endraw %}
