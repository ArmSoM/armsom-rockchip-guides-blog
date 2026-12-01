---
title: DDR帯域幅ツール:メモリトラフィックを測定し、Rockchipカウンターを解釈
description: DDR帯域幅測定は、ビデオ、AI、ディスプレイのワークロードが大量のメモリトラフィックを移動するかどうかを判断するのに役立ちます。
excerpt: DDR帯域幅測定は、ビデオ、AI、ディスプレイのワークロードが大量のメモリトラフィックを移動するかどうかを判断するのに役立ちます。
translation_key: rockchip-tool-ddr-bandwidth
slug: rockchip-tool-ddr-bandwidth
lang: ja
date: '2026-11-15'
author: ArmSoM
category: linux
products: []
tags:
- ArmSoM
- Rockchip
- ツール
- DDR帯域幅ツール
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

![DDR帯域幅ツール](/assets/rockchip-tools/flows/ddr-bandwidth-en.svg)

## 完全なDDR帯域幅マニュアルV1.4.1 {#complete-ddr-bandwidth-manual-v141}

ソースは、監視を DDR コマンドを観察およびカウントする関数として定義します。 製品表はチップ/カーネルがすべて言うが、テクニカル ガイドでは、サポートされているプラットフォームのに役立つ実際のツールをチェックする必要があります。 これは、ユニバーサルArmSoMのサポートの証拠ではありません。 チュートリアル、プラットフォーム、オプション、前提条件、出力、FAQ - フォロー。

### 1～3. . プラットフォームとオプション {#13-platforms-and-options}

```text
rk-msch-probe_vx.xx -h

Usage: [-c chip_name -d msecs -f freq -h help]
-c chip_name:
'rk312x' include rk3126,rk3128 and px3se
'rk322x' include rk3128h,rk3228a,rk3228b and rk3229
...
[option] -d msecs for sampling interval
[option] -f freq mean current ddr frequency unit MHz
-h for help
```

`-c`は、`rk3326`などの認識プラットフォームを選択します。 `-d`はミリ秒単位のサンプリング間隔、デフォルト1000 msです。 `-f`は、永久自動検出が失敗したときにMHzの現在のDDR周波数を供給します。 `-h`は助けを示します。 測定前のDDR周波数を修正し、誤った結果から周波数を変更することを防ぎます。 ソースは、`rk322x` の下の `rk3128h` をリストします。このスペルは保存され、別のチップと無声に交換されません。

### 4. . プレコンディションと周波数単位 {#4-preconditions-and-frequency-units}

```text
echo userspace > /sys/class/devfreq/dmc/governor
echo 780000000 > /sys/class/devfreq/dmc/userspace/set_freq
```

DDRの知事は`dmc_ondemand`でなければならず、マニュアルは`userspace`をお勧めします。 2 行目は、`-f` の MHz とは異なり、sysfs の Hz で表現される 780 MHz のソースです。 パス/周波数は、すべてのボードに存在しません。 次のエラーが表示された場合、現在の間隔を破棄します。 引用された診断は`sys`の前に`/`を省略します;それは出力として保存されます、実際の点検は上の絶対道を使用するべきです。

```text
Error: The DDR monitor time gets error!!!
Please check the devfreq governor is not 'dmc_ondemand'!!!
For example:
# cat sys/class/devfreq/dmc/governor
# dmc_ondemand
Please switch the devfreq governor to others, such as 'userspace'.
For example:
# echo userspace > /sys/class/devfreq/dmc/governor
Delete the result of this time!
```

### 5. .. 出力例とすべてのカウンター {#5-output-examples-and-every-counter}

これらは、ArmSoM測定ではなく、ベンダーソース出力です。 典型的なプラットフォームは、チャンネルで印刷します。 RK3588 は、すべてと CH0-CH3 を示しています。

```text
V1.06_20200629
ddr freq: 928Mhz
CH0:
ddr monitor statistics:
ddr load = 3251.23MB/s(43.76%) [RD:1859.93MB/s(25.03%), WR:1391.30MB/s(18.72%), ACT(access : active): 3.34, srex:0.54%, pdex:1.27%, clkstp:0.00%, lp:1.81%]

ddr freq: 2133Mhz
===========ALL=============CH0===============CH1==============CH2===============CH3========
LOAD:  4.51MB/s(0.03%),  1.23MB/s(0.04%),  1.13MB/s(0.03%),  1.16MB/s(0.04%),  1.00MB/s(0.03%)
RD:    2.57MB/s(0.02%),  0.74MB/s(0.02%),  0.65MB/s(0.02%),  0.67MB/s(0.02%),  0.51MB/s(0.02%)
WR:    1.94MB/s(0.01%),  0.49MB/s(0.02%),  0.48MB/s(0.02%),  0.49MB/s(0.02%),  0.48MB/s(0.01%)
===========================================================================================
```

| カウンター | 意味 |
|---|---|
| `ALL` | すべてのチャネルが結合される |
| `CHx` | チャネル x |
| `load / LOAD` | 帯域幅/そのチャネルのすべてのバンクを渡る積み荷 |
| `RD / WR` | すべてのバンクの帯域幅と比率を読み書き |
| `PRE` | すべてのコマンドのプレチャージシェア。別のハードウェアカウンターではなく、アクティブカウントを使用して、アクティブなペアリング |
| `ACT(access : active)` | 平均読み取り/書き込み/アクティブコマンド; より大きい意味より複雑なアクセス |
| `srex` | 自己リフレッシュの時間 |
| `pdex` | パワーダウンの時間 |
| `clkstp` | 時計停止の時刻 |
| `srpdex` | 自己リフレッシュパワーダウンの時間 |
| `dsmex` | ディープスリープモードの時刻 |
| `lp / LOW POWER` | 自己リフレッシュ、パワーダウン、クロックストップを含む低電力状態の時間 |

### 6. .. ミス/dev/mem {#6-missing-devmem}

```text
rk3568:/ # rk-msch-probe_vx.xx -c rk356x
open /dev/mem error: No such file or directory
```

カーネルは、登録アクセスを防止する`CONFIG_DEVMEM`が欠けています。 方法1: `CONFIG_DEVMEM=y`を実際の設定(ソース例は`android-11.config`)に追加し、ファームウェアを再構築します。 方法2:`make menuconfig`でDEVMEMを検索し、既存の設定を上書きせずに再構築できます。 物理的な記憶アクセスを調べるので、許可と展開要件を評価します。

```text
Symbol: DEVMEM [=y]
Type  : bool
Prompt: /dev/mem virtual device support
Location:
    -> Device Drivers
(1)   -> Character devices
  Defined at drivers/char/Kconfig:10

[*] /dev/mem virtual device support
```

## 適応性・検証 {#applicability-and-verification}

付属のツールコレクションのドキュメンテーションベースのワークフローです。 ご使用前に基板、SOC、キャリア、SDK/BSP、ホストアーキテクチャを必ず確認します。 フラッシュ、プロビジョニング、書き込みやハードウェアテストの登録は行いません。 あらゆるArmSoM製品に対するサポートは、パッケージの可用性が確立しません。

## GitHubツールディレクトリ、バージョン、SHA-256 {#github-tool-directory-versions-and-sha-256}

マッチング GitHub ディレクトリを開き、必要なホスト/バージョンを選択し、ファイルハッシュを検証し、ディレクトリ全体を抽出します。 リポジトリディレクトリのオープンリンク

[GitHubでツールディレクトリを開きます](https://github.com/ArmSoM/rockchip-tools/tree/main/downloads/ddr-bandwidth)

| プラットフォーム/バージョン | ファイル | SHA-256 |
|---|---|---|
| Linux ターゲット/マニュアル 1.4.1 | `ddr-bandwidth-linux-directory-snapshot.zip` | `198ec5ad23aedee97518936fb4c2810f3d92c415269fad56788e833811af612d` |

[GitHub・catalog.json](https://github.com/ArmSoM/rockchip-tools/blob/main/catalog.json)・[SHA256SUMS](https://github.com/ArmSoM/rockchip-tools/blob/main/SHA256SUMS)

## ソース文書と数字 {#source-documents-and-figures}

- Rockchip_Introduction_DDR_Bandwidth_Tool_CN.pdf

## 関連するワークフローを続行 {#continue-with-the-related-workflow}

- [RockchipDDR開発者ガイド:周波数、容量、検証、アイダイアグラムおよびECC](/ja/articles/037-rockchip-ddr/)
- [DDR_UserTool 1.41: ボードのDRDテスト構成を選択](/ja/articles/rockchip-tool-ddr-user-tool/)
- [Rockchipツールのダウンロードとワークフローインデックス](/ja/articles/rockchip-tools-download-guide/)

## 正しいArmSoMボードのドキュメントを見つける {#find-the-correct-armsom-board-documentation}

板およびキャリアの条件のために、プロダクト マニュアルを最初に使用して下さい。 以下は、このアーカイブされたツールがこれらの製品で検証されているという声明ではなく、プラットフォーム参照です。

[ArmSoM Docs](https://docs.armsom.org/)・[Sige7](https://www.armsom.org/sige7)/ [Docs](https://docs.armsom.org/armsom-sige7)・ [CM5](https://www.armsom.org/cm5)/ [Docs](https://docs.armsom.org/armsom-cm5)

{% endraw %}
