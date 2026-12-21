---
title: 'Rockchip DDR 開発者ガイド: 周波数、容量、検証、アイ ダイアグラム、および ECC'
description: 開発、トラブルシューティング、メモリ検証、アイスキャン、帯域幅、はんだ付け検査、および HAL ECC をカバーする完全な Rockchip DDR V2.7.2 テクニカル リファレンス。
translation_key: 037-rockchip-ddr
slug: 037-rockchip-ddr
lang: ja
date: '2026-10-16'
author: ArmSoM 編集部 · Rockchip 資料に基づく
category: linux
products: []
tags:
- DDR
- ECC
- RK3588
- RK3576
- Rockchip
keywords: ArmSoMRockchipDDR LPDDR4 LPDDR5 ECC RK3588 RK3576
excerpt: 開発、トラブルシューティング、メモリ検証、アイスキャン、帯域幅、はんだ付け検査、および HAL ECC をカバーする完全な Rockchip DDR V2.7.2 テクニカル リファレンス。
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

# Rockchip DDR 開発者ガイド: 周波数、容量、検証、アイ ダイアグラム、および ECC

これは Rockchip DDR V2.7.2 のプラットフォーム リファレンスであり、ArmSoM テスト レポートやすべてのボードがすべての機能をサポートすることを保証するものではありません。ソースは、いくつかの SoC 世代、Linux 3.0/3.10/4.4 以降のカーネル、Android、U-Boot、ローダー、Trust/ATF、および HAL にまたがっています。正確なボード、DRAM デバイスとルーティング、SoC、SDK/BSP ブランチ、DDR ビン、トラストおよびカーネルの組み合わせを確認します。 ArmSoM ボード固有の適応はハードウェア上で検証されていません。

中国語の記事は 110 ページの中国語 PDF に続きます。英語の記事は 115 ページの英語の PDF に続き、英語のテキスト全体がロシア語に翻訳されています。どちらもV2.7.2です。英語版には、英語版のツール インターフェイスを設定するための §6.2.1 が追加されており、第 6 章以降のセクション番号が変更されています。容量の計算、アイ マーカー、バージョン ステートメントおよびパスにもソースの不一致があります。これらは、暗黙的に結合されるのではなく、明示的にインラインで [編集ノート](/docs/rockchip-ddr/EDITORIAL-NOTES.md) に保持されます。

**運用上のリスク:** ファームウェアのプログラミング、電圧/周波数/容量の変更、RZQ の削除、ECC エラー挿入、メモリ ストレス テストは、ハードウェアやデータに損傷を与えたり、リセットを引き起こす可能性があります。 1.6V などのソース コマンドとデバッグ値は例であり、任意の ArmSoM ボードに対する推奨ではありません。 DRAM の仕様、回路図、電気的制限、および対応する SDK を確認します。データをバックアップし、制御されたテスト ハードウェアを使用します。ハードウェア コマンドは実行されませんでした。報告されたすべての観察と測定は情報源の例です。参照されているツール/リソース パスは、これらのバイナリがこの Web サイトとともに配布されていることを意味するものではありません。

公式リソース: [ArmSoM ドキュメント](https://docs.armsom.org/)、[Rockchip Linux](https://github.com/rockchip-linux)、[rkbin](https://github.com/rockchip-linux/rkbin)。

ソースの序文では、すべての Rockchip チップ向けの DDR SDRAM 開発が紹介されています。製品バージョン表には「すべてのチップセット / すべてのカーネル バージョン」と記載されています。これはソースが主張する範囲を説明するものであり、すべての組み合わせについて互換性が検証されているわけではありません。

| チップセット | カーネルのバージョン |
|---|---|
| すべてのチップセット | すべてのカーネル バージョン |

<!-- Source EN PDF p.7, block 0 -->

## 1. . 第一章 DDR開発者ガイドFAQ {#1-chapter-1-ddr-developer-guide-faq}

<!-- Source EN PDF p.7, block 1 -->

### 1.1 DDR ログの意味 {#11-what-the-meaning-of-ddr-log}

<!-- Source EN PDF p.7, block 2 -->

DDR ログには、ローダー内のログとカーネル内のログが含まれます。ローダー内のログは次のように解析されます。

<!-- Source EN PDF p.7, block 3 -->

```text
DDR Version 1.05 20170712//Version information of the DDR initialization code used to check
the version. From this line, you have entered the DDR initialization code.
In
SRX //If it prints SRX, means hot restart; without SRX, it means that it is cold boot. While
some chipset does not have this feature, there will not show SRX.
Channel a: DDR3 400MHz //The following log are the details of the DDR capacity. For more
explanation,please see the chapter"How to Check the Capacity of DDR".
Bus Width=32 Col=10 Bank=8 Row=15 CS=1 Die Bus-Width=16 Size=1024MB
Channel b: DDR3 400MHz
Bus Width=32 Col=10 Bank=8 Row=15 CS=1 Die Bus-Width=16 Size=1024MB
Memory OK //This is the result of DDR self-test, the first "Memroy OK" is the self-test
result of Channel a.
Memory OK //It is the self-test result of Channel b.If Channel a or b shows an error,
turning out that something wrong with the welding; no error, indicating that the current
self-test is good.But whether the entire DDR can work stably or not,also depends on the
subsequent stages of operation results.
OUT //After this line, the DDR initialization code is exited.
```

<!-- Source EN PDF p.7, block 4 -->

以下はカーネル 3.0 とカーネル 3.10 の DDR ログです。

<!-- Source EN PDF p.7, block 5 -->

```text
[ 0.528564] DDR DEBUG: version 1.00 20150126 //Version information
[ 0.528690] DDR DEBUG: Channel a: //The details of the DDR capacity
[ 0.528701] DDR DEBUG: DDR3 Device
[ 0.528716] DDR DEBUG: Bus Width=32 Col=10 Bank=8 Row=15 CS=1 Total Capability=1024MB
[ 0.528727] DDR DEBUG: Channel b:
[ 0.528736] DDR DEBUG: DDR3 Device
[ 0.528750] DDR DEBUG: Bus Width=32 Col=10 Bank=8 Row=15 CS=1 Total Capability=1024MB
//The following information about DDR specialize for DDR engineer debug, please ignore it.
//After "DDR DEBUG" print end, which means DDR initialization finishes in kernel.
```

<!-- Source EN PDF p.7, block 6 -->

カーネル 3.10 には、DDR 周波数スケーリング モジュールの出力情報である次のログもあります。

<!-- Source EN PDF p.8, block 7 -->

```text
[ 1.473637] ddrfreq: verion 1.2 20140526 //DDR frequency scaling module version
[ 1.473653] ddrfreq: normal 396MHz video_1080p 240MHz video_4k 396MHz dualview 396MHz
idle 0MHz suspend 200MHz reboot 396MHz //The frequencies which read from dts table are
corresponding to the different scenarios.
[ 1.473661] ddrfreq: auto-freq=1 //This line reflects load scaling functon is enable or
not,"1" means on,"0" means off.
[ 1.473667] ddrfreq: auto-freq-table[0] 240MHz //the table of the load scaling
[ 1.473673] ddrfreq: auto-freq-table[1] 324MHz
[ 1.473678] ddrfreq: auto-freq-table[2] 396MHz
[ 1.473683] ddrfreq: auto-freq-table[3] 528MHz
//If crash or block in this print porcedure,it is most likely DDR frequency scaling bug.
```

<!-- Source EN PDF p.8, block 8 -->

カーネル 3.10 以降のバージョンでは、DDR 容量情報がカーネルに出力されなくなりました。

<!-- Source EN PDF p.8, block 9 -->

### 1.2 Rockchip DDR ビンを完成した使用可能なローダーに統合する方法 {#12-how-to-integrate-rockchip-ddr-bin-into-a-completed-and-usable-loader}

<!-- Source EN PDF p.8, block 10 -->

1\。 DDR bin を、U-Boot プロジェクトの rk\rkbin\bin\ の対応するディレクトリに置きます。

<!-- Source EN PDF p.8, block 11 -->

2\。元の DDR bin ファイルを削除します。

<!-- Source EN PDF p.8, block 12 -->

3\。新しい DDR ビンの名前を、削除された名前に変更します。

<!-- Source EN PDF p.8, block 13 -->

4\。 U-Boot をコンパイルすると (「Rockchip-Developer-Guide-UBoot-nextdev.pdf」を参照)、対応するローダー ファイルが生成されます。

<!-- Source EN PDF p.8, block 14 -->

5\。ローダーのログより、ローダーが正しく更新されていることを確認してください。

<!-- Source EN PDF p.8, block 15 -->

すべてのプラットフォームの DDR bin に対応するディレクトリを以下のようにまとめます。

<!-- Source EN PDF p.9, block 16 -->

| チップの種類 | パス | 注記 |
|---|---|---|
| PX30 | rk\rkbin\bin\rk33\px30_ddr_333MHz_vX.XX.bin |  |
| PX3SE | rk\rkbin\bin\rk31\px3se_ddr_300MHz_vX.XX_uartX.bin |  |
| RK1808 | rk\rkbin\bin\rk1x\rk1808_ddr_XXXMHz_vX.XX.bin |  |
| RK3036 | rk\rkbin\bin\rk30\rk3036_ddr_XXXMHz_vX.XX.bin | 1 |
| RK3126 RK3126B RK3126C | rk\rkbin\bin\rk31\rk3126_ddr3_300MHz_vX.XX.bin |  |
| RK3128 | rk\rkbin\bin\rk31\rk3128_ddr_300MHz_vX.XX.bin |  |
| RK3288 | rk\rkbin\bin\rk32\rk3288_ddr_400MHz_vX.XX.bin |  |
| RK322x | rk\rkbin\bin\rk32\rk322x_ddr_XXXMHz_vX.XX.bin |  |
| RK322xh | rk\rkbin\bin\rk33\rk322xh_ddr_333MHz_vX.XX.bin |  |
| RK3308 | rk\rkbin\bin\rk33\rk3308_ddr_XXXMHz_uartX_mX_vX.XX.bin |  |
| RK3326 | rk\rkbin\bin\rk33\rk3326_ddr_333MHz_vX.XX.bin |  |
| RK3328 | rk\rkbin\bin\rk33\rk3328_ddr_XXXMHz_vX.XX.bin |  |
| RK3368 | rk\rkbin\bin\rk33\rk3368_ddr_600MHz_vX.XX.bin |  |
| RK3399 | rk\rkbin\bin\rk33\rk3399_ddr_XXXMHz_vX.XX.bin | 2 |
| RK3399PRO | rk\rkbin\bin\rk33\rk3399pro_ddr_XXXMHz_vX.XX.bin |  |
| RK3528 | rk\rkbin\bin\rk35\rk3528_ddr_XXXMHz_vX.XX.bin | 3 |
| RK3562 | rk\rkbin\bin\rk35\rk3562_ddr_XXXMHz_vX.XX.bin |  |
| RK3566 | rk\rkbin\bin\rk35\rk3566_ddr_XXXMHz_vX.XX.bin |  |
| RK3568 | rk\rkbin\bin\rk35\rk3568_ddr_XXXMHz_vX.XX.bin |  |
| RK3576 | rk\rkbin\bin\rk35\rk3576_ddr_lp4_XXXXMHz_lp5_XXXXMHz_vX.XX.bin |  |
| RK3588 | rk\rkbin\bin\rk35\rk3588_ddr_lp4_XXXXMHz_lp5_XXXXMHz_vX.XX.bin |  |
| RV1106 | rk\rkbin\bin\rv11\rv1106_ddr_XXXMHz_vX.XX.bin |  |
| RV1108 | rk\rkbin\bin\rv11\rv1108_ddr_vX.XX.bin |  |
| RV1126 | rk\rkbin\bin\rv11\rv1126_ddr_XXXMHz_vX.XX.bin |  |
| 未来の新しいプラットフォーム | それらはすべて同じ命名規則に従って rk\rkbin\bin ディレクトリに配置され、それぞれで検索することができます |  |

<!-- Source EN PDF p.9, block 17 -->

注1: rk\rkbin\RKBOOT\RK3036_ECHOMINIALL.iniまたはRK3036MINIALL.iniで指定された周波数を使用する。 そして、RK3036_ECHOMINIALL.iniはECHO製品に特別です、他のRK3036製品はRK3036MINIALL.iniを使用します。 ECHOマシンをチェックする方法に関しては、Rockchipシステム製品部門を参照してください。

<!-- Source EN PDF p.9, block 18 -->

注2: rk\rkbin\RKBOOT\RK3399MINIALL.iniファイルで指定された周波数を使用する。

<!-- Source EN PDF p.9, block 19 -->

注3:PCB非2層、DDR非-4BIT用のRK3528ハードウェア設計。 2層PCBまたは4BIT DDRについては、以下の「DDRビンの特別指示」を参照してください。

<!-- Source EN PDF p.10, block 20 -->

注 4: 新しいプラットフォームは、同様の命名規則に従って rk\rkbin\bin\ ディレクトリに配置され、自分で検索できます。

<!-- Source EN PDF p.10, block 21 -->

### 1.3 4 周波数ポイント DDR ビンを備えたプラットフォーム {#13-platform-with-4-frequency-points-ddr-bin}

<!-- Source EN PDF p.10, block 22 -->

次のプラットフォームの DDR bin ファイルにはすべて 4 つの DDR 周波数が含まれています。最高周波数ポイントは rv1126_ddr_924MHz_v1.05.bin などの DDR ビン名に反映され、最後の周波数ポイントは 924M です。

<!-- Source EN PDF p.10, block 23 -->

カーネルで使用できるのはこれら 4 つの周波数のみです。 4 つの周波数を変更する場合は、「DDR bin ファイルの変更」の章を参照してください。

<!-- Source EN PDF p.10, block 24 -->

一般に、デフォルトの 4 つの周波数は次のとおりです。

<!-- Source EN PDF p.10, block 25 -->

| プラットフォーム | ファイル | 周波数(MHz)を含む |
|---|---|---|
| RK3528 | rk3528_ddr_XXXMHz_vX.XX.bin | 324,528,780、およびファイル名の頻度 |
| RK3562 | rk3562_ddr_XXXMHz_vX.XX.bin | 324,528,780、およびファイル名の頻度 |
| RK3566 | rk3566_ddr_XXXMHz_vX.XX.bin | 324,528,780、およびファイル名の頻度 |
| RK3568 | rk3568_ddr_XXXMHz_vX.XX.bin | 324,528,780、およびファイル名の頻度 |
| RK3576 | rk3576_ddr_lp4_XXXXMHz_lp5_XXXXMHz_vX.XX.bin | LP4/LP4X:528,1068,1560 およびファイル名の周波数 LP5/LP5X:534,1320,1968 およびファイル名の頻度 |
| RK3588 | rk3588_ddr_lp4_XXXXMHz_lp5_XXXXMHz_vX.XX.bin | LP4/LP4X:528,1068,1560 およびファイル名の周波数 LP5/LP5X:534,1320,1968 およびファイル名の頻度 |
| RV1126 | rv1126_ddr_XXXMHz_vX.XX.bin | 328,528,784、およびファイル名の頻度 |

<!-- Source EN PDF p.10, block 26 -->

これら 4 つの周波数ポイントは、次のようにローダーのシリアル ポート ログから確認できます。

<!-- Source EN PDF p.10, block 27 -->

```text
DDR ... v1.14
LPDDR4X, 2112MHz
channel[0] BW=16 Col=10 Bk=8 CS0 Row=16/0 CS1 Row=16/0 CS=2 Die BW=16 Size=2048MB
channel[1] BW=16 Col=10 Bk=8 CS0 Row=16/0 CS1 Row=16/0 CS=2 Die BW=16 Size=2048MB
channel[2] BW=16 Col=10 Bk=8 CS0 Row=16/0 CS1 Row=16/0 CS=2 Die BW=16 Size=2048MB
channel[3] BW=16 Col=10 Bk=8 CS0 Row=16/0 CS1 Row=16/0 CS=2 Die BW=16 Size=2048MB
...
change to F1: 528MHz /* 4 DDR frequencies */
change to F2: 1068MHz
change to F3: 1560MHz
change to F0: 2112MHz
out
```

<!-- Source EN PDF p.10, block 28 -->

rkbin/tools/ddrbin_tool を使って、以下のような4つの周波数を読み取ります。

<!-- Source EN PDF p.10, block 29 -->

```text
./ddrbin_tool px30 -g gen_param.txt px30_ddr_333MHz_v1.15.bin
```

<!-- Source EN PDF p.10, block 30 -->

ddrbin_toolの詳細については、詳細な手順を参照してください。

<!-- Source EN PDF p.11, block 31 -->

### 1.4 DDR ビンの特別な命令 {#14-special-instructions-for-ddr-bin}

<!-- Source EN PDF p.11, block 32 -->

rk\rkbin\bin にある DDR bin ファイルについては、説明が必要な特別なものがいくつかあります。

<!-- Source EN PDF p.11, block 33 -->

RK3399

<!-- Source EN PDF p.11, block 34 -->

RK3399の異なるDDRタイプが異なる周波数をサポートしているため、DDRビン名はタイプ別に周波数を指定しないため、一部の顧客に対して混乱を引き起こします。以下は説明です。

<!-- Source EN PDF p.11, block 35 -->

| ファイル | DDR3/LP3: 周波数の出る積込み機(MHz) | DDR3/LP3:カーネル周波数(MHz) | LP4: 周波数の出る積込み機(MHz) | LP4:カーネル周波数(MHz) |
|---|---|---|---|---|
| rk33\rk3399_ddr_666MHz_v1.30.bin | 666 | <=666 | 416 | 328, 416, 666, 856 |
| rk33\rk3399_ddr_800MHz_v1.30.bin | 800 | <=800 | 856 | 328,416, 666, 856 |
| rk33\rk3399_ddr_933MHz_v1.30.bin | 933 | <=933 | 856 | 328, 416, 666, 856, 933 |

<!-- Source EN PDF p.11, block 36 -->

「eyescan」接尾辞が付いたビン

<!-- Source EN PDF p.11, block 37 -->

Eyescan の接尾辞が付いた DDR ビンは、DDR 信号の 2D アイ ダイアグラムを取得できるローダーを合成するために使用されます。

<!-- Source EN PDF p.11, block 38 -->

```text
rk\rkbin\bin\rk35\rk3566_ddr_1056MHz_eyescan_v1.16.bin
```

<!-- Source EN PDF p.11, block 39 -->

```text
rk\rkbin\bin\rk35\rk3588_ddr_lp4_2112MHz_lp5_2736MHz_eyescan_v1.11.bin
```

<!-- Source EN PDF p.11, block 40 -->

```text
rk\rkbin\bin\rk35\rk3562_ddr_1332MHz_eyescan_v1.04.bin
```

<!-- Source EN PDF p.11, block 41 -->

```text
rk\rkbin\bin\rk35\rk3568_ddr_1560MHz_eyescan_v1.16.bin
```

<!-- Source EN PDF p.11, block 42 -->

「ウルトラ」接尾辞が付いたビン

<!-- Source EN PDF p.11, block 43 -->

電子書籍用の超低電力。次のような電子書籍ハードウェアで使用されます。

<!-- Source EN PDF p.11, block 44 -->

```text
rk\rkbin\bin\rk35\rk3566_ddr_XXXMHz_ultra_v1.10.bin
```

<!-- Source EN PDF p.11, block 45 -->

```text
rk\rkbin\bin\rk35\rk3562_ddr_XXXMHz_ultra_v1.05.bin
```

<!-- Source EN PDF p.11, block 46 -->

「tb」接尾辞が付いたビン

<!-- Source EN PDF p.11, block 47 -->

クイックブートに使用されます。使用する場合は、DDR タイプに対応するビンを選択する必要があります。

<!-- Source EN PDF p.11, block 48 -->

```text
rk\rkbin\bin\rv11\rv1126_tpl_XXXMHz_ddr4_tb_v1.08.bin
```

<!-- Source EN PDF p.11, block 49 -->

```text
rk\rkbin\bin\rv11\rv1126_tpl_XXXMHz_ddr3_tb_v1.08.bin
```

<!-- Source EN PDF p.11, block 50 -->

```text
rk\rkbin\bin\rv11\rv1126_tpl_XXXMHz_lp3_tb_v1.08.bin
```

<!-- Source EN PDF p.11, block 51 -->

```text
rk\rkbin\bin\rv11\rv1126_tpl_XXXMHz_lp4_tb_v1.08.bin
```

<!-- Source EN PDF p.11, block 52 -->

RV1106の速いブートのために、使用されるDDR3のために使用されて

<!-- Source EN PDF p.11, block 53 -->

```text
rk\rkbin\bin\rv11\rv1106_ddr_924MHz_tb_v1.13.bin
```

<!-- Source EN PDF p.12, block 54 -->

3528「PCB」付き

<!-- Source EN PDF p.12, block 55 -->

4BIT DDR 設計の場合

<!-- Source EN PDF p.12, block 56 -->

```text
rk\rkbin\bin\rk35\rk3528_ddr_1056MHz_4BIT_PCB_v1.07.bin
```

<!-- Source EN PDF p.12, block 57 -->

2層PCB設計の場合

<!-- Source EN PDF p.12, block 58 -->

```text
rk\rkbin\bin\rk35\rk3528_ddr_1056MHz_2L_PCB_v1.07.bin
```

<!-- Source EN PDF p.12, block 59 -->

### 1.5 DDR bin ファイルを変更する {#15-modify-the-ddr-bin-file}

<!-- Source EN PDF p.12, block 60 -->

上の章で説明した DDR bin ファイルは、起動時に DDR を初期化するために使用されます。 Rockchip が提供するツールを使用して、DDR bin ファイルを変更して、DDR 初期化パラメータ、DDR 周波数を変更したり、シリアル ポートを閉じたり、シリアル ポートのボー レートを変更したりすることができます。

<!-- Source EN PDF p.12, block 61 -->

rk_ddrBin_tool_windows

<!-- Source EN PDF p.12, block 62 -->

ユーザインターフェースのツールで使いやすいrk_ddrBin_tool_windowsを使うことをお勧めします。

<!-- Source EN PDF p.12, block 63 -->

ツールは次の場所から入手できます。

<!-- Source EN PDF p.12, block 64 -->

```text
https://redmine.rock-chips.com/documents/49 -> rk_ddrBin_tool_windows_Vx.xx.7z
```

<!-- Source EN PDF p.12, block 65 -->

通常、複数の圧縮パッケージが存在するため、それらをすべてダウンロードして解凍する必要があります。

<!-- Source EN PDF p.12, block 66 -->

ツールのヘルプの下に、使用ガイドがあります。

<!-- Source EN PDF p.12, block 67 -->

```text
rkbin/tools/ddrbin_tool
```

<!-- Source EN PDF p.12, block 68 -->

このツールはコマンドラインモードです。 rkbinプロジェクトで、rkbin/tools/ddrbin_tool

<!-- Source EN PDF p.12, block 69 -->

ドキュメントはrkbin/tools/ddrbin_tool_user_guide.txtです

<!-- Source EN PDF p.12, block 70 -->

よく見られる変更:

<!-- Source EN PDF p.12, block 71 -->

DDR周波数の変更

<!-- Source EN PDF p.12, block 72 -->

4 つの DDR 周波数のみをサポートする SOC については、「4 つの周波数ポイント DDR ビンを備えたプラットフォーム」の章を参照してください。

<!-- Source EN PDF p.12, block 73 -->

DDRタイプに応じて対応する4周波数を変更できます。 例えば、以下の4つの周波数はLPDDR4のを示しています

<!-- Source EN PDF p.12, block 74 -->

![ソース技術図 — PDF 12](/docs/rockchip-ddr/assets/en-p12-figure1.webp)

編集可能なスクリーンショットの転写 (元のフィールドと値):

| パラメータ | 値 | 有効範囲 | ユニット | 説明 |
|---|---|---|---|---|
| lp4_freq | 2112 | 300-2133 | MHz | DDR の初期周波数(FSP_0) |
| lp4_f1_freq_mhz | 528 | 300-2133 | MHz | DDR FSP_1 の周波数のスケーリング |
| lp4_f2_freq_mhz | 1068 | 300-2133 | MHz | DDR FSP_2 の周波数のスケーリング |
| lp4_f3_freq_mhz | 1560 | 300-2133 | MHz | DDR FSP_3 の周波数のスケーリング |

<!-- Source EN PDF p.12, block 75 -->

シリアルポートを変更する

<!-- Source EN PDF p.12, block 76 -->

![ソース技術図 — PDF 12](/docs/rockchip-ddr/assets/en-p12-figure2.webp)

編集可能なスクリーンショットの転写 (元のフィールドと値):

| パラメータ | 値 | 有効範囲 | ユニット | 説明 |
|---|---|---|---|---|
| UART ID | 0 |  | — | UART ID; 0xf は UART 出力を無効にします |

<!-- Source EN PDF p.12, block 77 -->

シリアルポートのボーレートを変更する

<!-- Source EN PDF p.13, block 78 -->

![ソース技術図 — PDF 13](/docs/rockchip-ddr/assets/en-p13-figure1.webp)

編集可能なスクリーンショットの転写 (元のフィールドと値):

| パラメータ | 値 | 有効範囲 | ユニット | 説明 |
|---|---|---|---|---|
| UART ID | 0 |  | — | UART ID; 0xf は UART 出力を無効にします |
| uart iomux | 0 |  | — | UART IOMUX |
| UARTボーレート | 1500000 |  | bps | 115200 または 1500000 をサポート |

<!-- Source EN PDF p.13, block 79 -->

### 1.6 U-Boot で DDR 周波数を変更する方法 {#16-how-to-change-ddr-frequency-in-u-boot}

<!-- Source EN PDF p.13, block 80 -->

RK322x

<!-- Source EN PDF p.13, block 81 -->

以下の変更方法は、RK322x でのみサポートされています。この方法は、カーネル-3.10 コードの arch/arm/boot/dts/rk322x.dtsi を修正することです。

<!-- Source EN PDF p.13, block 82 -->

```text
dram: dram {
    compatible = "rockchip,rk322x-dram";
    status = "okay";
    dram_freq = <786000000>;
    rockchip,dram_timing = <&dram_timing>;
};
```

<!-- Source EN PDF p.13, block 83 -->

上記のコードブロックで「dram_freq」を変更し、ここでユニットをHzで変更する必要があります。この周波数は自由に選択できます。

<!-- Source EN PDF p.13, block 84 -->

U-Boot はこの DTS を自動的に解析し、読み取って対応する周波数に合わせます。

<!-- Source EN PDF p.13, block 85 -->

RK3576/RK3588

<!-- Source EN PDF p.13, block 86 -->

次の変更方法は、RK3576とRK3588によってのみサポートされています。 ローダーがDDRを初期化すると、これらのプラットフォームは、その後のカーネル使用のために4 DDR周波数を一緒に初期化し、デフォルトで最高周波数で loader を終了し、次の手順を続行します。

<!-- Source EN PDF p.13, block 87 -->

次の F1、F2、F3、F0 がこれら 4 つの周波数です。デフォルトでは、F0 で終了します。

<!-- Source EN PDF p.13, block 88 -->

```text
DDR ... v1.14
LPDDR4X, 2112MHz
channel[0] BW=16 Col=10 Bk=8 CS0 Row=16/0 CS1 Row=16/0 CS=2 Die BW=16 Size=2048MB
channel[1] BW=16 Col=10 Bk=8 CS0 Row=16/0 CS1 Row=16/0 CS=2 Die BW=16 Size=2048MB
channel[2] BW=16 Col=10 Bk=8 CS0 Row=16/0 CS1 Row=16/0 CS=2 Die BW=16 Size=2048MB
channel[3] BW=16 Col=10 Bk=8 CS0 Row=16/0 CS1 Row=16/0 CS=2 Die BW=16 Size=2048MB
...
change to F1: 528MHz /* 4 DDR frequencies */
change to F2: 1068MHz
change to F3: 1560MHz
change to F0: 2112MHz
out
```

<!-- Source EN PDF p.13, block 89 -->

U-Boot で DDR 周波数を変更する必要がある場合は、ローダーを終了する周波数のみを変更する必要があります。

<!-- Source EN PDF p.14, block 90 -->

「DDR bin ファイルを変更」で説明したツールで、boot_fsp パラメータを見つけ、F0/F1/F2/F3 の周波数を loader を終了する頻度として使用できます。このように、U-Boot の DDR 周波数を変更できます。

<!-- Source EN PDF p.14, block 91 -->

![ソース技術図 — PDF 14](/docs/rockchip-ddr/assets/en-p14-figure1.webp)

編集可能なスクリーンショットの転写 (元のフィールドと値):

| パラメータ | 値 | 有効範囲 | ユニット | 説明 |
|---|---|---|---|---|
| boot_fsp | 0 |  | — | 初期化後にシステムに入力される DDR 周波数: 0=fsp0、1=fsp1、2=fsp2、3=fsp3 |

<!-- Source EN PDF p.14, block 92 -->

### 1.7 カーネルでDDR周波数スケーリング機能を有効/無効にする方法 {#17-how-to-enabledisable-the-ddr-frequency-scaling-function-in-the-kernel}

<!-- Source EN PDF p.14, block 93 -->

まず、チップがカーネルで DDR 周波数スケーリングをサポートしていることを確認します。その後、次の方法で周波数スケーリング機能を有効または無効にできます。

<!-- Source EN PDF p.14, block 94 -->

カーネル 4.4 以降のバージョンの場合は、dts で最後の dmc ノードを見つける必要があります。カーネル内の DDR スケーリング機能を無効にするには、ステータスを「無効」に変更します。逆に、「ok」に変更すると、DDR 周波数スケーリングが有効になります。

<!-- Source EN PDF p.14, block 95 -->

注1: RK3576 および RK3588 では、dts dmc ノードを介して DDR のスケーリング機能を有効にした後、"center-supply" と "mem-supply" dmc ノードの下にあるattribute が、実際の製品ハードウェアで使用される電源接続に基づいて正しく設定されているかを確認します。これらの属性の構成値は、DDR モジュールに電力を供給するレギュレータノードの名前を表しています。

<!-- Source EN PDF p.14, block 96 -->

SOC 側と LOGIC 側。

<!-- Source EN PDF p.14, block 97 -->

RK3576のデフォルトは中心供給= `<&vdd_ddr_s0>`、mem供給= `<&vdd_logic_s0>`です。

<!-- Source EN PDF p.14, block 98 -->

RK3588のデフォルトは中心供給= `<&vdd_ddr_s0>`、mem供給= `<&vdd_log_s0>`です。

<!-- Source EN PDF p.14, block 99 -->

dmc ノードにこの属性がない場合、dmc ドライバーはロードに失敗します。カーネルログは以下の通りです。

<!-- Source EN PDF p.14, block 100 -->

```text
rockchip-dmc dmc: Cannot get the regulator "center"
```

<!-- Source EN PDF p.14, block 101 -->

注 2: 他のプラットフォームの場合は、dts dmc ノードを通じて DDR スケーリング機能を有効にした後、dmc ノードの下の「center-supply」属性が、実際の製品ハードウェアで使用される電源接続に基づいて正しく設定されているかどうかを確認します。この属性の設定値は、SOC 側の DDR モジュールに電力を供給するレギュレータ ノードの名前を表します。

<!-- Source EN PDF p.14, block 102 -->

RK3399のデフォルトは中心供給= `<&vdd_center>`です;

<!-- Source EN PDF p.14, block 103 -->

そしてPX30/RK3568/RV1126のような他のプラットホームのためのデフォルトは中心供給=`<&vdd_logic>`です。

<!-- Source EN PDF p.14, block 104 -->

dmc ノードにこの属性がない場合、dmc ドライバーはロードに失敗します。カーネルログは以下の通りです。

<!-- Source EN PDF p.14, block 105 -->

```text
rockchip-dmc dmc: Cannot get the regulator "center"
```

<!-- Source EN PDF p.14, block 106 -->

注 3: dfi ノードのステータスを dmc ノードと一貫性を保つことをお勧めします。遅延コードで dfi ノードによって dmc ノードが制限され、dfi ノードが「無効」になると dmc ノードが無効になるためです。

<!-- Source EN PDF p.14, block 107 -->

例えば、RK3399 EVB では、最終 dmc ノードは arch/arm64/boot/dts/rockchip/rk3399-evb.dtsi です。

<!-- Source EN PDF p.15, block 108 -->

```text
&dfi {
    status = "okay";
};
&dmc {
    center-supply = <&vdd_center>; /* This requires the customer to configure it according
to the actual hardware circuit*/
    status = "okay"; /* enable kernel DDR scaling function */
    ...
};
```

<!-- Source EN PDF p.15, block 109 -->

```text
&dfi {
    status = "disabled";
};
&dmc {
    status = "disabled"; /* disable kernel DDR scaling function */
    ...
};
```

<!-- Source EN PDF p.15, block 110 -->

カーネル 3.10 では、dts の最終 clk_ddr_dvfs_table ノードを見つける必要があります。 ステータスを「無効化」に変更して、カーネル内の DDR スケーリング機能を無効にします。 逆に、「カイ」に変更すると、DDR スケーリング機能が有効になります。

<!-- Source EN PDF p.15, block 111 -->

例えば、RK3288 SDK ボードの最終 clk_ddr_dvfs_table は arch/arm/boot/dts/rk3288-tb_8846.dts です。

<!-- Source EN PDF p.15, block 112 -->

```text
&clk_ddr_dvfs_table {
    ...
    status="okay"; /* enable kernel DDR scaling function */
};
```

<!-- Source EN PDF p.15, block 113 -->

```text
&clk_ddr_dvfs_table {
    ...
    status="disabled"; /* disable kernel DDR scaling function */
};
```

<!-- Source EN PDF p.15, block 114 -->

カーネル3.0では、ボードレベルの borad\*\*.c ファイルで dvfs_ddr_table を変更する必要があります。このファイルでは、テーブルの DDR_FREQ_NORMAL 周波数のみを 1 つだけ残して、DDR が周波数を変更できないようにします。

<!-- Source EN PDF p.15, block 115 -->

例えば、RK3066 SDK ボードの基板は、以下の arch/arm/mach-rk30/board-rk30-sdk.c にインストールされます。

<!-- Source EN PDF p.15, block 116 -->

```text
/* This table enable DDR scaling function */
static struct cpufreq_frequency_table dvfs_ddr_table[] = {
    {.frequency = 200 * 1000 + DDR_FREQ_SUSPEND, .index = 1050 * 1000},
    {.frequency = 300 * 1000 + DDR_FREQ_VIDEO, .index = 1050 * 1000},
    {.frequency = 400 * 1000 + DDR_FREQ_NORMAL, .index = 1125 * 1000},
    {.frequency = CPUFREQ_TABLE_END},
};
/* This table disable DDR scaling function */
static struct cpufreq_frequency_table dvfs_ddr_table[] = {
    //{.frequency = 200 * 1000 + DDR_FREQ_SUSPEND, .index = 1050 * 1000},
    //{.frequency = 300 * 1000 + DDR_FREQ_VIDEO, .index = 1050 * 1000},
    {.frequency = 400 * 1000 + DDR_FREQ_NORMAL, .index = 1125 * 1000},
    {.frequency = CPUFREQ_TABLE_END},
};
```

<!-- Source EN PDF p.16, block 118 -->

### 1.8 初期化状態での DDR スケーリングの組み込みを禁止する方法 {#18-how-to-prohibit-ddr-scaling-include-in-initialization-state}

<!-- Source EN PDF p.16, block 119 -->

前のトピックは、DDRスケーリング機能を有効にまたは無効にする方法について話します。, scaling.Butなしで実行するマシンを維持します。初期化には例外があります。,DDRは、電源を入れたときに、ddr_initで一度周波数をスケールアップします, 高性能のためのDDRタイミングを更新します。そのため、DDRスケーリング機能を無効にする必要がある場合は、ddr_initに含まれます, あなたは、章に参照されたコードを変更する必要があります "DDRを有効にする方法/無効化するには、SROLLの動作の頻度と、次のコード:

<!-- Source EN PDF p.16, block 120 -->

カーネル 4.4 以降のバージョンの場合

<!-- Source EN PDF p.16, block 121 -->

章「カーネルのDDR周波数スケーリング機能を有効にする方法/無効化」に続くだけ、DDR周波数スケーリングは、ddr_initに含まれる作業を停止します。

<!-- Source EN PDF p.16, block 122 -->

カーネル3.10の場合

<!-- Source EN PDF p.16, block 123 -->

破片のタイプ: RK322X

<!-- Source EN PDF p.16, block 124 -->

コードの場所: カーネルにコードはありません

<!-- Source EN PDF p.16, block 125 -->

方法: dram ノードを「無効」のみに変更します。

<!-- Source EN PDF p.16, block 126 -->

```text
dram: dram {
    compatible = "rockchip,rk322x-dram";
    status = "disabled"; /* Please,modify here! */
    dram_freq = <786000000>;
    rockchip,dram_timing = <&dram_timing>;
};
```

<!-- Source EN PDF p.16, block 127 -->

チップタイプ: RK3188

<!-- Source EN PDF p.16, block 128 -->

コードの場所: ddr_init() ファイルの機能 arch/arm/mach-rockchip/ddr_rk30.c

<!-- Source EN PDF p.16, block 129 -->

チップタイプ: RK3288

<!-- Source EN PDF p.16, block 130 -->

コードの場所: ddr_init() ファイルの機能 arch/arm/mach-rockchip/ddr_rk32.c

<!-- Source EN PDF p.16, block 131 -->

チップタイプ: RK3126B、RK3126C ファームウェアtrust.img なし

<!-- Source EN PDF p.16, block 132 -->

コードの場所: ddr_init() ファイルの機能 arch/arm/mach-rockchip/ddr_rk3126b.c

<!-- Source EN PDF p.16, block 133 -->

破片のタイプ: RK3126/RK3128

<!-- Source EN PDF p.16, block 134 -->

コードの場所: ./arch/arm/mach-rockchip/ddr_rk3126.cZ () ファイル内の機能 ddr_init()

<!-- Source EN PDF p.16, block 135 -->

方法: ddr_init() 関数コードの次の行をコメントアウトします:

<!-- Source EN PDF p.17, block 136 -->

```text
if(freq != 0)
    value = clk_set_rate(clk, 1000*1000*freq);
else
    value = clk_set_rate(clk, clk_get_rate(clk));
```

<!-- Source EN PDF p.17, block 137 -->

チップタイプ: RV1108

<!-- Source EN PDF p.17, block 138 -->

コードの場所: ddr_init() ファイルの機能 arch/arm/mach-rockchip/ddr_rv1108.c

<!-- Source EN PDF p.17, block 139 -->

方法: ddr_init() 関数コードの次の行をコメントアウトします:

<!-- Source EN PDF p.17, block 140 -->

```text
if (freq == 0)
_ddr_change_freq(ddr_freq_current);
else
_ddr_change_freq(freq);
```

<!-- Source EN PDF p.17, block 141 -->

他のチップは、trust.imgとファームウェアのRK3126BとRK3126Cを含んだ、唯一の章「カーネル内のDDR周波数スケーリング機能を有効にする/無効にする方法」を実行する必要がある、DDR周波数スケーリングは、ddr_initに含まれている作業を停止します。 カーネル3.0用

<!-- Source EN PDF p.17, block 142 -->

```text
Code Path
```

<!-- Source EN PDF p.17, block 143 -->

| チップの種類 | コードパス |
|---|---|
| RK3066 | arch/arm/mach-rk30/ddr.c、ddr_init ()機能 |
| RK3026, RK3028A | arch/arm/mach-rk2928/ddr.c、ddr_init ()機能 |

<!-- Source EN PDF p.17, block 144 -->

```text
arch/arm/mach-rk2928/ddr.c, ddr_init() function
```

<!-- Source EN PDF p.17, block 145 -->

方法:ddr_init()関数コードの次の行をコメントアウトします

<!-- Source EN PDF p.17, block 146 -->

```text
if(freq != 0)
    value=ddr_change_freq(freq);
else
    value=ddr_change_freq(clk_get_rate(clk_get(NULL, "ddr"))/1000000);
```

<!-- Source EN PDF p.17, block 147 -->

### 1.9 DDR容量の確認方法 {#19-how-to-check-the-ddr-capacity}

<!-- Source EN PDF p.17, block 148 -->

おおよそのDDR容量を調べる場合は、以下のコマンドを使用してMemTotal容量を確認してください。この容量は実際より少し小さく見えるため、整数値として見積もってください。

<!-- Source EN PDF p.17, block 149 -->

```text
root@rk3399:/ # cat /proc/meminfo
MemTotal: 3969804 kB
```

<!-- Source EN PDF p.17, block 150 -->

DDR 容量の詳細が必要な場合は、次に従ってください。

<!-- Source EN PDF p.17, block 151 -->

DDR 容量は 2 か所に表示されます。これは、ローダーとカーネルの DDR 初期化段階にあります。カーネル 4.4 以降のバージョンでは DDR 容量情報の出力はありません。カーネル 3.10 では一部のチップに DDR 容量情報があります (以下の表を参照)。ローダーの DDR 容量の詳細は、すべてのチップで利用できます。ローダーに表示される DDR 容量はシリアル ポートでキャプチャする必要があります。ADB を使用している場合は、この部分が見逃されます。

<!-- Source EN PDF p.18, block 152 -->

| チップの種類 | ロード | カーネル3.0/3.10/カーネル4.4以降バージョン |
|---|---|---|
| RK3026 | √ | √ |
| RK3028A | √ | √ |
| RK3036 | √ | × |
| RK3066 | √ | √ |
| RK3126 | √ | √ |
| RK3126B、RK3126Cとtrust.img | √ | × |
| RK3126B、RK3126Cなしtrust.img | √ | √ |
| RK3128 | √ | √ |
| RK3188 | √ | √ |
| RK322x | √ | × |
| RK322xh | √ | × |
| RK3288 | √ | √ |
| RK3328 | √ | × |
| RK3368 | √ | × |
| RK3399 | √ | × |
| RV1108 | √ | × |
| その他のSOC | √ | × |

<!-- Source EN PDF p.18, block 153 -->

√ は印刷能力があることを意味します

<!-- Source EN PDF p.18, block 154 -->

×は印刷能力がないことを意味します

<!-- Source EN PDF p.18, block 155 -->

DDR の詳細には、DDR タイプ、周波数、チャネル（a / b）、バス幅（BW）、行、列（col）、バンク（BK）、CS、ダイのバス幅（die BW）、容量（総容量）が含まれます。

<!-- Source EN PDF p.18, block 156 -->

SoC に DDR チャネルが一つだけある場合、総容量は「Size」または「Total capacity」の値です。チャネルが二つある場合は、両チャネルの「Size」または「Total capacity」を合計します。

<!-- Source EN PDF p.18, block 157 -->

ローダーの DDR 容量の詳細は次のとおりです。

<!-- Source EN PDF p.19, block 158 -->

```text
DDR Version 1.05 20170712
In
Channel a: DDR3 400MHz
Bus Width=32 Col=10 Bank=8 Row=15 CS=1 Die Bus-Width=16 Size=1024MB
Channel b: DDR3 400MHz
Bus Width=32 Col=10 Bank=8 Row=15 CS=1 Die Bus-Width=16 Size=1024MB
Memory OK
Memory OK
OUT
```

<!-- Source EN PDF p.19, block 159 -->

カーネルの DDR 容量の詳細は次のとおりです。

<!-- Source EN PDF p.19, block 160 -->

```text
[ 0.528564] DDR DEBUG: version 1.00 20150126
[ 0.528690] DDR DEBUG: Channel a:
[ 0.528701] DDR DEBUG: DDR3 Device
[ 0.528716] DDR DEBUG: Bus Width=32 Col=10 Bank=8 Row=15 CS=1 Total Capability=1024MB
[ 0.528727] DDR DEBUG: Channel b:
[ 0.528736] DDR DEBUG: DDR3 Device
[ 0.528750] DDR DEBUG: Bus Width=32 Col=10 Bank=8 Row=15 CS=1 Total Capability=1024MB
[ 0.528762] DDR DEBUG: addr=0xd40000
```

<!-- Source EN PDF p.19, block 161 -->

### 1.10 DDR容量の変更 {#110-modify-ddr-capacity}

<!-- Source EN PDF p.19, block 162 -->

現在、すべての Rockchip プラットフォームの DDR 容量は自動的に認識されるため、顧客が DDR 容量を設定する必要はありません。 Methods for modifying DDR capacity are provided here, mainly for customers to evaluate performance or evaluate the impact of reducing DDR capacity.

<!-- Source EN PDF p.19, block 163 -->

「Rockchip_Developer_Guide_UBoot_Nextdev_CN」→「CH08 デバッグ方法」→「DDR容量の修正」で、別の変更方法が提供されます。

<!-- Source EN PDF p.19, block 164 -->

起動すると、DDR 初期化コードは U-Boot に DDR 容量を渡します。U-Boot は安全なメモリを取り除き、カーネルに渡します。 U-Boot ステージ中にカーネルに渡された DDR 容量を変更できます。

<!-- Source EN PDF p.19, block 165 -->

コードの場所:

<!-- Source EN PDF p.19, block 166 -->

```text
./arch/arm/mach-rockchip/param.c
```

<!-- Source EN PDF p.19, block 167 -->

変更手順:

<!-- Source EN PDF p.19, block 168 -->

1\。現在の DDR 容量情報を表示するための印刷を追加します。

<!-- Source EN PDF p.19, block 169 -->

```text
struct memblock *param_parse_ddr_mem(int *out_count)
{
    ...
    for (i = 0, n = 0; i < count; i++, n++) {
        base = t->u.ddr_mem.bank[i];
        size = t->u.ddr_mem.bank[i + count];
        printf("base:0x%llx, size:0x%llx\n", base, size); //Add this line to print
        /* 0~4GB */
        if (base < SZ_4GB) {
            mem[n].base = base;
            mem[n].size = ddr_mem_get_usable_size(base, size);
    ...
}
```

<!-- Source EN PDF p.20, block 171 -->

上記の変更を加えた後、U-Boot を再コンパイルしてダウンロードします。新しい U-Boot 起動ログには、次の出力があります。

<!-- Source EN PDF p.20, block 172 -->

```text
U-Boot 2017.09-g0236dc3682-220712-dirty #hcy (Aug 04 2022 - 10:46:07 +0800)
Model: Rockchip RK3568 Evaluation Board
PreSerial: 2, raw, 0xfe660000
DRAM: base:0x0, size:0x40000000 //This line is the output we added
```

<!-- Source EN PDF p.20, block 173 -->

で

<!-- Source EN PDF p.20, block 174 -->

```text
base:0x0, size:0x40000000
```

<!-- Source EN PDF p.20, block 175 -->

下図に示すように、DRAM 空間は 1 つあり、ベースアドレスは 0x0、サイズは 0x40000000 です。

<!-- Source EN PDF p.20, block 176 -->

![ソース技術図 - PDF 20](/docs/rockchip-ddr/assets/en-p20-figure1.webp)

<!-- Source EN PDF p.20, block 177 -->

U-Boot がカーネルを起動する前に、U-Boot は一部のセキュア メモリを削除し、次のように DDR 容量情報をカーネルに渡します。

<!-- Source EN PDF p.20, block 178 -->

```text
Adding bank: 0x00200000 - 0x08400000 (size: 0x08200000) //After removing the secure memory
block
Adding bank: 0x09400000 - 0x40000000 (size: 0x36c00000) //After removing the secure memory
block
Total: 1182.666 ms
Starting kernel ...
[ 0.000000] Booting Linux on physical CPU 0x0000000000 [0x412fd050]
```

<!-- Source EN PDF p.21, block 179 -->

2\。上記のDDR容量情報の記述方法を理解した上で、変更を行ってください。

<!-- Source EN PDF p.21, block 180 -->

以下の図の領域 1 の位置に示すように、DRAM スペースの一部がシステムに追加されたとします。次の変更を加えることができます。

<!-- Source EN PDF p.21, block 181 -->

![ソース技術図 - PDF 21](/docs/rockchip-ddr/assets/en-p21-figure1.webp)

<!-- Source EN PDF p.21, block 182 -->

```text
struct memblock *param_parse_ddr_mem(int *out_count)
{
    ...
    /* extend top ram size */
    if (t->u.ddr_mem.flags & DDR_MEM_FLG_EXT_TOP)
        gd->ram_top_ext_size = t->u.ddr_mem.data[0];
    //Modify DDR capacity information,starting here
    count = 2;
    t->u.ddr_mem.count = count;
    t->u.ddr_mem.bank[0] = 0x0; //Region 0 base address
    t->u.ddr_mem.bank[0 + count] = 0x40000000 - 0x0; //Region 0 size
    t->u.ddr_mem.bank[1] = 0x70000000; //Region 1 base address
    t->u.ddr_mem.bank[1 + count] = 0x80000000 - 0x70000000; //Region 1 size
    t->u.ddr_mem.hash = 0;
    ///Modify DDR capacity information, end here
    /* normal ram size */
    count = t->u.ddr_mem.count;
    mem = calloc(count + MEM_RESV_COUNT, sizeof(*mem));
    if (!mem) {
        printf("Calloc ddr memory failed\n");
        return 0;
    }
    ...
    for (i = 0, n = 0; i < count; i++, n++) {
        base = t->u.ddr_mem.bank[i];
        size = t->u.ddr_mem.bank[i + count];
        printf("base:0x%llx, size:0x%llx\n", base, size);
        /* 0~4GB */
        if (base < SZ_4GB) {
            mem[n].base = base;
            mem[n].size = ddr_mem_get_usable_size(base, size);
    ...
}
```

<!-- Source EN PDF p.22, block 184 -->

次のコードの分析に焦点を当ててみましょう。

<!-- Source EN PDF p.22, block 185 -->

```text
    count = 2; //Indicates that there are 2 blocks of DRAM space
    t->u.ddr_mem.count = count; //Must be written like this
    t->u.ddr_mem.bank[0] = 0x0;
    t->u.ddr_mem.bank[0 + count] = 0x40000000 - 0x0; //The array index must have "+count"
    //Region base address plus Region size is One group, how many groups there are, must be
the same as the "count" above
    t->u.ddr_mem.bank[1] = 0x70000000;
    t->u.ddr_mem.bank[1 + count] = 0x80000000 - 0x70000000; //The array index must have
"+count"
    t->u.ddr_mem.hash = 0; //Must be written like this
```

<!-- Source EN PDF p.22, block 186 -->

U-Boot を再コンパイルしてダウンロードします。新しいブート ログでは、変更が有効になっていることがわかります。

<!-- Source EN PDF p.22, block 187 -->

```text
...
U-Boot 2017.09-g0236dc3682-220712-dirty #hcy (Aug 04 2022 - 10:46:07 +0800)
Model: Rockchip RK3568 Evaluation Board
PreSerial: 2, raw, 0xfe660000
DRAM: base:0x0, size:0x40000000
base:0x70000000, size:0x10000000 //this is what we have added
...
Adding bank: 0x00200000 - 0x08400000 (size: 0x08200000)
Adding bank: 0x09400000 - 0x40000000 (size: 0x36c00000)
Adding bank: 0x70000000 - 0x80000000 (size: 0x10000000) //this is what we have added
Total: 1182.666 ms
Starting kernel ...
[ 0.000000] Booting Linux on physical CPU 0x0000000000 [0x412fd050]
```

<!-- Source EN PDF p.22, block 188 -->

お客様がまだ DRAM を 1 つしか持っていないが、サイズを 0x80000000 に変更したい場合は、次のコードを追加できます。

<!-- Source EN PDF p.23, block 189 -->

```text
count = 1; //Indicates that there is 1 block
t->u.ddr_mem.count = count; //Must be written like this
t->u.ddr_mem.bank[0] = 0x0;
t->u.ddr_mem.bank[0 + count] = 0x80000000 - 0x0; //The array index must have "+count"
t->u.ddr_mem.hash = 0; //Must be written like this
```

<!-- Source EN PDF p.23, block 190 -->

==注意: DRAM 容量は、実ストレージがないとシステムに異常が発生するため、自由に増やすことはできません。通常は小さいサイズに変更して評価します。理解を容易にするために、Region1 がここの例に追加されています。==

<!-- Source EN PDF p.23, block 191 -->

### 1.11 Check DDR frequency {#111-check-ddr-frequency}

<!-- Source EN PDF p.23, block 192 -->

by devfreq

<!-- Source EN PDF p.23, block 193 -->

DDR 周波数スケーリング機能が有効な場合、現在の DDR 周波数は次のノードを通じて取得できます。

<!-- Source EN PDF p.23, block 194 -->

```text
cat /sys/class/devfreq/dmc/cur_freq
```

<!-- Source EN PDF p.23, block 195 -->

```text
console:/ # cat /sys/class/devfreq/dmc/cur_freq
780000000
```

<!-- Source EN PDF p.23, block 196 -->

によって clk_summary

<!-- Source EN PDF p.23, block 197 -->

```text
cat /sys/kernel/debug/clk/clk_summary | grep scmi_clk_ddr
```

<!-- Source EN PDF p.23, block 198 -->

または

<!-- Source EN PDF p.23, block 199 -->

```text
cat /sys/kernel/debug/clk/clk_summary | grep sclk_ddrc
```

<!-- Source EN PDF p.23, block 200 -->

または

<!-- Source EN PDF p.23, block 201 -->

```text
cat /sys/kernel/debug/clk/clk_summary | grep sclk_ddr
```

<!-- Source EN PDF p.23, block 202 -->

カーネルのバージョンによって異なります。

<!-- Source EN PDF p.23, block 203 -->

```text
console:/ # cat /sys/kernel/debug/clk/clk_summary | grep scmi_clk_ddr
scmi_clk_ddr 0 0 0 2736000000 0 0 50000
/*2736000000 is the DDR frequency in Hz, that is, 2736MHz*/
```

<!-- Source EN PDF p.23, block 204 -->

### 1.12 DDR周波数を変更する方法 {#112-how-to-modify-ddr-frequency}

<!-- Source EN PDF p.23, block 205 -->

カーネルには、シナリオ頻度スケーリングと読み込み頻度スケーリングという 2 つの戦略があります。カーネル 4.4 (およびそれ以降のバージョン) とカーネル 3.10 の間の操作にはいくつかの違いがあります。

<!-- Source EN PDF p.23, block 206 -->

カーネル 4.4 以降のバージョン:

<!-- Source EN PDF p.24, block 207 -->

シナリオ周波数スケーリング手段:指定されたシナリオを入力し、DDR周波数は、負荷周波数スケーリング機能が無効になった場合SYS_STATUS_XXXによって定義される対応する周波数に変更されます。逆に、負荷周波数スケーリング機能が有効になり、実際のDDRステータスに基づいて周波数を増加または減少し、上限/下差値の定義値が、周波数はSYS_STATUS_XXXから値よりも低下しません。

<!-- Source EN PDF p.24, block 208 -->

ロード周波数スケーリング手段: 周波数は、すべてのシナリオの負荷状態に依存しますが、SYS_STATUS_XXX .Only から定義された値よりも高いです。特別な SYS_STATUS_NORMAL は、ロード周波数値で置換され、SYS_STATUS_NORMAL ではなく、最低の頻度は自動分freqによって制御されました。

<!-- Source EN PDF p.24, block 209 -->

カーネル 3.10:

<!-- Source EN PDF p.24, block 210 -->

シナリオ周波数スケーリング手段:特定のシナリオを入力し、SYS_STATUS_XXXの値にDDR周波数変更を行い、ロード周波数スケーリング機能が有効になっているにもかかわらず、これ以上変化しません。

<!-- Source EN PDF p.24, block 211 -->

頻度スケールリングをロードして下さい:それはシナリオSYS_STATUS_NORMAL、DDRの頻度を交換するのに使用されていますSYS_STATUS_NORMALだけ負荷状態に依存します。

<!-- Source EN PDF p.24, block 212 -->

DDR 周波数を変更するには、カーネル ブランチによって個別に処理する必要があります。

<!-- Source EN PDF p.24, block 213 -->

PX30S/RK3326Sは、背面の「PX30S/RK3326S DDR周波数選択」を参照してください

<!-- Source EN PDF p.24, block 214 -->

「4 周波数ポイント DDR ビンを備えたプラットフォーム」の章にリストされているプラットフォームについては、裏面の「4 周波数ポイント DDR ビンを備えたプラットフォーム、その DDR 周波数の選択」を参照してください。

<!-- Source EN PDF p.24, block 215 -->

カーネル4.4では、dts で dmc ノードを取得する必要があります。例えば、RK3399 EVB の dmc ノードは arch/arm64/boot/dts/rockchip/rk3399-evb.dtsi と arch/arm64/boot/dts/rockchip/rk3399.dtsi にあります。

<!-- Source EN PDF p.24, block 216 -->

```text
&dmc {
    status = "okay";
    center-supply = <&vdd_center>;
    upthreshold = <40>;
    downdifferential = <20>;
    system-status-freq = <
        /*system status freq(KHz)*/
        SYS_STATUS_NORMAL 800000
        SYS_STATUS_REBOOT 528000
        SYS_STATUS_SUSPEND 200000
        SYS_STATUS_VIDEO_1080P 200000
        SYS_STATUS_VIDEO_4K 600000
        SYS_STATUS_VIDEO_4K_10B 800000
        SYS_STATUS_PERFORMANCE 800000
        SYS_STATUS_BOOST 400000
        SYS_STATUS_DUALVIEW 600000
        SYS_STATUS_ISP 600000
    >;
    /* Each line is used as a group of data, "min_bw "and "max_bw" represent the bandwidth
requirement corresponded by vop.When the requirement value fallling between the range of
"min_bw" and "max_bw", the DDR frequency needs to increase the frequency specified by
"freq", and is valid at "auto-freq-en=1" */
    vop-bw-dmc-freq = <
    /* min_bw(MB/s) max_bw(MB/s) freq(KHz) */
        0 577 200000
        578 1701 300000
        1702 99999 400000
    >;
    auto-min-freq = <200000>;
};
```

<!-- Source EN PDF p.25, block 218 -->

```text
dmc: dmc {
    compatible = "rockchip,rk3399-dmc";
    devfreq-events = <&dfi>;
    interrupts = <GIC_SPI 1 IRQ_TYPE_LEVEL_HIGH 0>;
    clocks = <&cru SCLK_DDRCLK>;
    clock-names = "dmc_clk";
    ddr_timing = <&ddr_timing>;
    /* DDR utilization exceeds 40%, starts to increase frequency when "auto-freq-en=1 " */
    upthreshold = <40>;
    /* DDR utilization less than 20%, start to reduce frequency when "auto-freq-en=1 " */
    downdifferential = <20>;
    system-status-freq = <
    /*system status freq(KHz)*/
    /* It is valid when "auto-freq-en=0". It indicates that this scene is in common use
except for the following scenes */
    SYS_STATUS_NORMAL 800000
    /* It means the DDR frequency before reboot. When auto-freq-en=1, this frequency will be
used as the min value and increased according to the load status */
    SYS_STATUS_REBOOT 528000
    /* It means the DDR frequency at early suspend. When auto-freq-en=1, this frequency will
be used as the min value and increased according to the load status */
    SYS_STATUS_SUSPEND 200000
    /* It means the DDR frequency at playing 1080P video.When auto-freq-en=1, this frequency
will be used as the min value and increased according to the load status */
    SYS_STATUS_VIDEO_1080P 300000
    /* It means the DDR frequency at playing 4K video When auto-freq-en=1, this frequency
will be used as the min value and increased according to the load status */
    SYS_STATUS_VIDEO_4K 600000
    /* It means the DDR frequency at playing 4K 10bit video. When auto-freq-en=1, this
frequency will be used as the min value and increased according to the load status */
    SYS_STATUS_VIDEO_4K_10B 800000
    /* It means the DDR frequency at performance mode.When auto-freq-en=1, this frequency
will be used as the min value and increased according to the load status */
    SYS_STATUS_PERFORMANCE 800000
    /* It means the DDR frequency at touching,getting higher frequency from low in order to
improve touching respond.When auto-freq-en=1, this frequency will be used as the min value
and increased according to the load status */
    SYS_STATUS_BOOST 400000
    /* It means the DDR frequency at dual display mode.When auto-freq-en=1, this frequency
will be used as the min value and increased according to the load status */
    SYS_STATUS_DUALVIEW 600000
    /* It means the DDR frequency at ISP mode.When auto-freq-en=1, this frequency will be
used as the min value and increased according to the load status */
    SYS_STATUS_ISP 600000
    >;
    /* When auto-freq-en=1, this frequency will be used as the min value of
SYS_STATUS_NORMAL scenario */
    auto-min-freq = <400000>;
    /* The value equals to 1,which indicates this function is on, to 0,which means off.If it
is on, "SYS_STATUS_NORMAL" will be taken by the load frequency completely and the lowest
frequency is" auto-min-freq" instead of "SYS_STATUS_NORMAL".That means,it takes the
frequency defined by this scene as the lowest frequency and the system will increase or
reduece DDR frequency through "upthreshold/downdifferential" according to DDR utilization */
    auto-freq-en = <1>;
    status = "disabled";
};
```

<!-- Source EN PDF p.26, block 220 -->

==Note 1=: カーネル4.4周波数電圧は、カーネル3.10と異なる、それは周波数がdmc_opp_tableによってリストされたopp-hzに等しいときだけ、この周波数で実行されます。もし周波数がopp-hz未満の場合、逆に、それと互換性があり、それは、オップ-hz上限を超えた場合は、それは、opp-hz .Soによって制限されます、あなたが制御されたくない場合は、あなたはdmc_opp_tableを懸念する必要があります。

<!-- Source EN PDF p.26, block 221 -->

```text
dmc_opp_table: opp-table3 {
    opp-200000000 {
        /* When the DDR frequency equals to 200MHz,this voltage is effective;less than
200MHz,running at 200MHz */
        opp-hz = /bits/ 64 <200000000>;
        opp-microvolt = <825000>; //vdd_center voltage
    };
    ...
    opp-800000000 {
        opp-hz = /bits/ 64 <800000000>;
        opp-microvolt = <900000>;
    };
};
```

<!-- Source EN PDF p.26, block 222 -->

各設定の意味を理解した後、変更が必要なシーンに応じて、対応する周波数定義を変更します。 auto-freq-en=1 の場合、周波数を制御することは適切ではありません。問題を特定するために周波数を下げる場合は、auto-freq-en 値を 0 に設定し、目的を達成するために各シーンで定義された周波数値を変更します。

<!-- Source EN PDF p.26, block 223 -->

==Note 2=: RK3399 LPDDR4 および RV1126 プラットフォームの場合、DDR 周波数スケーリングでサポートされている周波数は、ローダーステージで決定され、これらの周波数は DDR 初期化段階のシリアルポートを介して出力され、dmc_opp_table が定義するカーネルの周波数はそれに対応する必要があります。

<!-- Source EN PDF p.26, block 224 -->

たとえば、RV1126 をロード機ステージで印刷した DDR 周波数は 328MHz、528MHz、784MHz、924MHz なので、dmc_opp_table はこれら4つの周波数だけを定義することができます。

<!-- Source EN PDF p.26, block 225 -->

```text
change to: 328MHz
change to: 528MHz
change to: 784MHz
change to: 924MHz(final freq)
```

<!-- Source EN PDF p.26, block 226 -->

```text
dmc_opp_table: dmc-opp-table {
    compatible = "operating-points-v2";
    opp-328000000 {
        opp-hz = /bits/ 64 <328000000>;
        opp-microvolt = <800000>;
    };
    opp-528000000 {
        opp-hz = /bits/ 64 <528000000>;
        opp-microvolt = <800000>;
    };
    opp-784000000 {
        opp-hz = /bits/ 64 <784000000>;
        opp-microvolt = <800000>;
    };
    opp-924000000 {
        opp-hz = /bits/ 64 <924000000>;
        opp-microvolt = <800000>;
    };
};
```

<!-- Source EN PDF p.27, block 228 -->

周波数が dmc_opp_table で定義され、 loader が矛盾している場合、カーネル dmc ドライバーが DDR 周波数スケーリングを実行すると、周波数の不一致の問題が発生します。 ログは次のようにします。

<!-- Source EN PDF p.27, block 229 -->

```text
rockchip-dmc dmc: Get wrong frequency, Request 1056000000, Current 924000000
```

<!-- Source EN PDF p.27, block 230 -->

カーネル3.10 では、dts のノード clk_ddr_dvfs_table を検索する必要があります。例えば、RK3288 SDK の最後のノード clk_ddr_dvfs_table は arch/arm/boot/dts/rk3288-tb_8846.dts です。

<!-- Source EN PDF p.27, block 231 -->

```text
&clk_ddr_dvfs_table {
    /* The logic voltage corresponding to the DDR frequency, if the frequency in "freq-
table" or "bd-freq-table" is larger than the maximum frequency here, the corresponding
voltage cannot be found and can not switched to the corresponding frequency. At this time,
you need to add frequency voltage table here */
    operating-points = <
        /* KHz uV */
        200000 1050000
        300000 1050000
        400000 1100000
        533000 1150000
        >;
    freq-table = <
        /*status freq(KHz)*/
        /* It is valid only when "auto-freq-en=0".And it indicates that this scene is common
use scene except for the following scenes */
        SYS_STATUS_NORMAL 400000
        /* DDR frequency at the early suspend */
        SYS_STATUS_SUSPEND 200000
        /* DDR frequency at playing 1080P video */
        SYS_STATUS_VIDEO_1080P 240000
        /* DDR frequency at playing 4K video */
        SYS_STATUS_VIDEO_4K 400000
        /* DDR frequency at playing 60FPS video */
        SYS_STATUS_VIDEO_4K_60FPS 400000
        /* DDR frequency at performance mode */
        SYS_STATUS_PERFORMANCE 528000
        /* DDR frequency at dual display */
        SYS_STATUS_DUALVIEW 400000
        /* DDR frequency at touching,getting higher frequency from low in order to improve
touching respond */
        SYS_STATUS_BOOST 324000
        /* DDR frequency at ISP */
        SYS_STATUS_ISP 400000
        >;
    bd-freq-table = <
        /* bandwidth freq */
        5000 800000
        3500 456000
        2600 396000
        2000 324000
    >;
    /* After the load frequency scaling turned on,where the "SYS_STATUS_NORMAL" scenario, it
will switch between several frequencies listed by this table according to the DDR bandwidth
utilization */
    auto-freq-table = <
        240000
        324000
        396000
        528000
        >;
    /* The value equals to "1", indicating that the load frequency conversion function is
enabled; equals to 0, means disabled. After the load frequency conversion function turning
on, the "SYS_STATUS_NORMAL" scene frequency scaling will be completely replaced by the load
scaling frequency */
    auto-freq=<1>;
    /*
     * 0: use standard flow
     * 1: vop dclk never divided
     * 2: vop dclk always divided
     */
    vop-dclk-mode = <0>;
    status="okay";
};
```

<!-- Source EN PDF p.28, block 233 -->

各設定の意味を理解した後、変更が必要なシーンに応じて、対応する周波数定義を変更します。 auto-freq-en=1 の場合、周波数を制御することは適切ではありません。問題を特定するために周波数を下げる場合は、auto-freq-en 値を 0 に設定し、目的を達成するために各シーンで定義された周波数値を変更します。

<!-- Source EN PDF p.28, block 234 -->

==注意: 電圧がこの周波数で動作できることを確認する必要があります==。電圧を変更する方法については、「特定の DDR 周波数に対応する電圧を変更する方法」の章を参照してください。

<!-- Source EN PDF p.28, block 235 -->

カーネル3.10 では、ボードのドキュメント borad-\*\*.c で dvfs_ddr_table を検索する必要があります。例えば、RK3066 SDK の dvfs_ddr_table は arch/arm/mach-rk30/board-rk30-sdk.c にあります。

<!-- Source EN PDF p.29, block 236 -->

```text
static struct cpufreq_frequency_table dvfs_ddr_table[] = {
    /* DDR frequency at the early suspend */
    {.frequency = 200 * 1000 + DDR_FREQ_SUSPEND, .index = 1050 * 1000},
    /* DDR frequency at playing video */
    {.frequency = 300 * 1000 + DDR_FREQ_VIDEO, .index = 1050 * 1000},
    /* it indicates that this scene is common use scene except for above two scenes */
    {.frequency = 400 * 1000 + DDR_FREQ_NORMAL, .index = 1125 * 1000},
    {.frequency = CPUFREQ_TABLE_END},
};
```

<!-- Source EN PDF p.29, block 237 -->

Kernel 3.0には3つのシーンしかありません。DDRの周波数は.frequencyの「200\*1000」と周波数ユニットはここでKHzです。 "+ DDR_FREQ_SUSPEND"の文字列は無視できます。

<!-- Source EN PDF p.29, block 238 -->

==注意: 電圧がこの周波数で動作できることを確認する必要があります==。電圧を変更する方法については、「特定の DDR 周波数に対応する電圧を変更する方法」の章を参照してください。

<!-- Source EN PDF p.29, block 239 -->

#### 1.12.1 RK3399 LPDDR4は928MHzの修正方法を支える {#1121-rk3399-lpddr4-supports-928mhz-modification-method}

<!-- Source EN PDF p.29, block 240 -->

1\. rkbinディレクトリのRKBOOT/RK3399MINIALL.iniファイルを変更し、933MHz DDRビンファイルを選択し、ローダーをパックします。

<!-- Source EN PDF p.29, block 241 -->

```text
diff --git a/RKBOOT/RK3399MINIALL.ini b/RKBOOT/RK3399MINIALL.ini
index d8e71dd7..3e20f255 100755
--- a/RKBOOT/RK3399MINIALL.ini
+++ b/RKBOOT/RK3399MINIALL.ini
@@ -5,7 +5,7 @@ MAJOR=1
 MINOR=26
 [CODE471_OPTION]
 NUM=1
-Path1=bin/rk33/rk3399_ddr_800MHz_v1.27.bin
+Path1=bin/rk33/rk3399_ddr_933MHz_v1.27.bin
 Sleep=1
 [CODE472_OPTION]
 NUM=1
@@ -14,7 +14,7 @@ Path1=bin/rk33/rk3399_usbplug_v1.26.bin
 NUM=2
 LOADER1=FlashData
 LOADER2=FlashBoot
-FlashData=bin/rk33/rk3399_ddr_800MHz_v1.27.bin
+FlashData=bin/rk33/rk3399_ddr_933MHz_v1.27.bin
 FlashBoot=bin/rk33/rk3399_miniloader_v1.26.bin
 [OUTPUT]
 PATH=rk3399_loader_v1.27.126.bin
```

<!-- Source EN PDF p.29, block 242 -->

パック ローダー ファイルをマシンにダウンロードした後、シリアル ポートによって出力されるログから、ローダーが 5 つの周波数スケーリング (416MHz、856MHz、328MHz、666MHz、928MHz) をサポートしていることがわかります。 The current running DDR frequency is 856MHz.

<!-- Source EN PDF p.30, block 243 -->

```text
DDR Version 1.27 20211018
In
...
support 416 856 328 666 928 MHz, current 856MHz
OUT
```

<!-- Source EN PDF p.30, block 244 -->

2\. カーネルの dts dmc_opp_table ノードを変更し、 opp- 928000000 テーブル内のステータス ="okay" にステータス = "disabled" を変更したり、直接削除したりします。

<!-- Source EN PDF p.30, block 245 -->

```text
                opp-928000000 {
                        opp-hz = /bits/ 64 <928000000>;
                        opp-microvolt = <900000>;
- status = "disabled";
                };
```

<!-- Source EN PDF p.30, block 246 -->

3\. カーネルのdts dmcノードを変更し、システムスタタス・フレクテーブル内のすべての「856000」を「928000」に変更するか、このドキュメントを参照する 「DDR周波数の変更方法」章では、SYS_STATUS_XXX関連のシナリオ周波数スケーリングが記述されているので、実際のプロジェクトで異なるシナリオのDDR帯域幅要件に応じて選択的に変更できます。

<!-- Source EN PDF p.30, block 247 -->

#### 1.12.2 PX30S/RK3326S DDRの頻度選択 {#1122-px30srk3326s-ddr-frequency-selection}

<!-- Source EN PDF p.30, block 248 -->

RK3326S/PX30S プラットフォームの場合、サポートされる周波数ポイントは 4 つだけです。これらは、 arch/arm64/boot/dts/rockchip/px30s-dram-default-timing.dtsi の ddrx_params ノードと arch/arm64/boot/dts/rockchip/px30.dtsi の px30s_dmc_opp_table ノードによって構成されます。

<!-- Source EN PDF p.30, block 249 -->

ddrx_params ノードの場合、DDR3 が例の場合は、freq_0、freq_1、freq_2、ddr3_params の freq_3 を設定する必要があります。 DDR4 の場合は、freq_0、freq_1、freq_2、freq_3 を ddr4_params に設定してください。

<!-- Source EN PDF p.30, block 250 -->

px30s_dmc_opp_tableノードでは、DDRのすべてのタイプが単一の周波数テーブルを共有しています。 有効周波数はfreq_0、freq_1、freq_2、ddrx_paramsのfreq_3に対応する必要があります。 例えば、LPDDR4の場合、px30s_dmc_opp_tableの有効な周波数はfreq_0、freq_1、freq_2、freq_3 lpddr4_paramsに対応しなければなりません。 構成は次のとおりです。

<!-- Source EN PDF p.30, block 251 -->

```text
px30s_dmc_opp_table: px30s-dmc-opp-table {
    compatible = "operating-points-v2";
    opp-328000000 {
        opp-hz = /bits/ 64 <328000000>;
        opp-microvolt = <1000000>;
    };
    opp-666000000 {
        opp-hz = /bits/ 64 <666000000>;
        opp-microvolt = <1000000>;
    };
    opp-786000000 {
        opp-hz = /bits/ 64 <786000000>;
        opp-microvolt = <1000000>;
    };
    opp-924000000 {
        opp-hz = /bits/ 64 <924000000>;
        opp-microvolt = <1000000>;
    };
    /* 1056M only for LP4 */
    opp-1056000000 {
        opp-hz = /bits/ 64 <1056000000>;
        opp-microvolt = <1000000>;
        status = "disabled";
    };
};
```

<!-- Source EN PDF p.31, block 253 -->

```text
/ {
    ...
    lpddr4_params: lpddr4-params {
        ...
        /* freq info, freq_0 is final frequency, unit: MHz */
        freq_0 = <924>;
        freq_1 = <328>;
        freq_2 = <666>;
        freq_3 = <786>;
        ...
    };
};
```

<!-- Source EN PDF p.31, block 254 -->

LPDDR4 が 1056 MHz を実行する必要がある場合、freq_0、freq_1、freq_2、lpddr4_params の freq_3 の周波数値の 1 つを変更する必要があります。 さらに、px30s_dmc_opp_table ノードは古い周波数ポイントを無効にし、1056000000 の周波数ポイントを追加する必要があります。

<!-- Source EN PDF p.31, block 255 -->

The new configuration is as follows:

<!-- Source EN PDF p.31, block 256 -->

```text
px30s_dmc_opp_table: px30s-dmc-opp-table {
    compatible = "operating-points-v2";
    opp-328000000 {
        opp-hz = /bits/ 64 <328000000>;
        opp-microvolt = <1000000>;
    };
    opp-666000000 {
        opp-hz = /bits/ 64 <666000000>;
        opp-microvolt = <1000000>;
    };
    opp-786000000 {
        opp-hz = /bits/ 64 <786000000>;
        opp-microvolt = <1000000>;
    };
    opp-924000000 {
        opp-hz = /bits/ 64 <924000000>;
        opp-microvolt = <1000000>;
        status = "disabled";
    };
    /* 1056M only for LP4 */
    opp-1056000000 {
        opp-hz = /bits/ 64 <1056000000>;
        opp-microvolt = <1000000>;
    };
};
```

<!-- Source EN PDF p.32, block 258 -->

```text
/ {
    ...
    lpddr4_params: lpddr4-params {
        ...
        /* freq info, freq_0 is final frequency, unit: MHz */
        freq_0 = <1056>;
        freq_1 = <328>;
        freq_2 = <666>;
        freq_3 = <786>;
        ...
    };
};
```

<!-- Source EN PDF p.32, block 259 -->

#### 1.12.3 4 周波数ポイント DDR ビンを備えたプラットフォーム、その DDR 周波数選択 {#1123-platform-with-4-frequency-points-ddr-bin-its-ddr-frequency-selection}

<!-- Source EN PDF p.32, block 260 -->

章「4つの周波数ポイントDDRビンとプラットフォーム」にリストされているプラットフォームで、RV1126を除くすべての他のプラットフォームは、このセクションで記述するメソッドと互換性があります。

<!-- Source EN PDF p.32, block 261 -->

これらのプラットフォームのローダーは周波数を 4 回変更し、対応する周波数のトレーニング結果を保存します。

<!-- Source EN PDF p.32, block 262 -->

次の F1、F2、F3、F0 がこれら 4 つの周波数です。デフォルトでは、F0 で終了します。

<!-- Source EN PDF p.32, block 263 -->

```text
DDR ... v1.14
LPDDR4X, 2112MHz
channel[0] BW=16 Col=10 Bk=8 CS0 Row=16/0 CS1 Row=16/0 CS=2 Die BW=16 Size=2048MB
channel[1] BW=16 Col=10 Bk=8 CS0 Row=16/0 CS1 Row=16/0 CS=2 Die BW=16 Size=2048MB
channel[2] BW=16 Col=10 Bk=8 CS0 Row=16/0 CS1 Row=16/0 CS=2 Die BW=16 Size=2048MB
channel[3] BW=16 Col=10 Bk=8 CS0 Row=16/0 CS1 Row=16/0 CS=2 Die BW=16 Size=2048MB
...
change to F1: 528MHz /* 4 DDR frequencies*/
change to F2: 1068MHz
change to F3: 1560MHz
change to F0: 2112MHz
out
```

<!-- Source EN PDF p.32, block 264 -->

これらのプラットフォームでは、DDR周波数スケーリングでサポートされている周波数もローダーステージで決定されますが、カーネルdmcドライバはサポートするDDR周波数値を自動的に取得します。そのため、dmc_opp_table周波数マッチングの問題はありません。 これらのプラットフォームのカーネルdmcノードは次のとおりです。

<!-- Source EN PDF p.32, block 265 -->

```text
dmc: dmc {
    ...
    system-status-freq = <
    /*system status freq(KHz)*/
    SYS_STATUS_NORMAL DMC_FREQ_LEVEL_MID_HIGH
    SYS_STATUS_REBOOT DMC_FREQ_LEVEL_MID_LOW
    ...
    SYS_STATUS_SUSPEND DMC_FREQ_LEVEL_LOW
    ...
    SYS_STATUS_PERFORMANCE DMC_FREQ_LEVEL_HIGH
    ...
    >;
    ...
};
```

<!-- Source EN PDF p.33, block 267 -->

各シーンに対応する周波数は、もはや直接の頻度ではなく、DMC_FREQ_LEVEL_HIGHなどの定義です。 これらの定義は、自動的にローダーの4つの周波数に一致させることができます。 「DDR binファイルを修正」メソッドを使用して、4つの周波数を変更した場合、DMC_FREQ_LEVEL_HIGHとその他の定義は変更された4つの周波数に自動的に変更できます。 上記の4つの周波数をブートするとき、関係として対応します。

<!-- Source EN PDF p.33, block 268 -->

| マクロ定義 | 周波数 | 説明する |
|---|---|---|
| DMC_FREQ_LEVEL_HIGH | F0 2112MHz | 最高周波数 |
| DMC_FREQ_LEVEL_MID_HIGH | F3 1560MHz | 準高周波 |
| DMC_FREQ_LEVEL_MID_LOW | F2 1068MHz | 亜低周波 |
| DMC_FREQ_LEVEL_LOW | F1 528MHz | 最低周波数 |

<!-- Source EN PDF p.33, block 269 -->

F0、F1、F2、および F3 に対応する周波数値を変更するには、「DDR bin ファイルの変更」を参照してください。

<!-- Source EN PDF p.33, block 270 -->

SYS_STATUS_NORMAL や SYS_STATUS_REBOOT などのシナリオに対応する周波数を変更するには、対応する周波数を DMC_FREQ_LEVEL_HIGH、DMC_FREQ_LEVEL_MID_HIGH、DMC_FREQ_LEVEL_MID_LOW、または DMC_FREQ_LEVEL_LOW のいずれかに置き換えます。

<!-- Source EN PDF p.33, block 271 -->

### 1.13 特定の DDR 周波数に対応する電圧を変更する方法 {#113-how-to-modify-the-voltage-corresponding-to-a-certain-ddr-frequency}

<!-- Source EN PDF p.33, block 272 -->

コマンドで電圧を変更してバグを特定したい場合は、次の方法を使用します。 カーネル 4.4 以降のバージョン: /sys/kernel/debug/regulator/ ノードを通じて特定のレギュレータの電圧を直接調整できます。 DDR 周波数を最初に固定する必要があります。そうしないと、ここでの調整電圧が DDR 周波数スケーリングの調整電圧と競合します。 DDR 固定周波数リファレンスの章「DDR 周波数を固定する方法」。

<!-- Source EN PDF p.33, block 273 -->

3588 のレギュレーション電圧を例に挙げます。

<!-- Source EN PDF p.33, block 274 -->

```text
cat /sys/kernel/debug/regulator/vdd_ddr_s0/voltage
echo 700000 > /sys/kernel/debug/regulator/vdd_ddr_s0/voltage
```

<!-- Source EN PDF p.34, block 275 -->

各プラットフォームの DDR 周波数に対応する電圧を変更するために調整する必要があるレギュレータは次のとおりです。

<!-- Source EN PDF p.34, block 276 -->

| プラットフォーム | 調整が必要なノード |
|---|---|
| RK3308/RK3308B | 「vdd_core」または「vdd_log」 |
| RK3576 | 「vdd_logic_s0」と「vdd_ddr_s0」 |
| RK3588 | 「vdd_log_s0」と「vdd_ddr_s0」 |
| その他のSOC | 「vdd_center」または「vdd_logic」 |

<!-- Source EN PDF p.34, block 277 -->

カーネル4.4: カーネルをコンパイルする必要があります。"pm_tests"オプションを選択します(ARCH=arm64メニュー設定 - >デバイスドライバ-> SOC(システムオンチップ)の特定のドライバ -> Rockchip pm_testサポート )

<!-- Source EN PDF p.34, block 278 -->

カーネル 3.10: カーネルをコンパイルし、"pm_tests" オプションを開きます(メニューコンフィグ -> システムタイプ -> /sys/pm_tests/サポート )。

<!-- Source EN PDF p.34, block 279 -->

DDR 電圧を変更するコマンドは次のとおりです。

<!-- Source EN PDF p.34, block 280 -->

RK3399

<!-- Source EN PDF p.34, block 281 -->

```text
echo set vdd_center 900000 > /sys/pm_tests/clk_volt
```

<!-- Source EN PDF p.34, block 282 -->

その他のチップ

<!-- Source EN PDF p.34, block 283 -->

```text
echo set vdd_logic 1200000 > /sys/pm_tests/clk_volt
```

<!-- Source EN PDF p.34, block 284 -->

もし "pm_tests" やコマンドが要件を満たしていない場合は、カーネルファームウェアを以下のように変更する必要があります。

<!-- Source EN PDF p.34, block 285 -->

カーネル4.4では、dts のノード dmc_opp_table を見つける必要があります。 例えば、RK3399 EVB のノードは arch/arm64/boot/dts/rockchip/rk3399-opp.dtsi の RK3368 のノードは arch/arm64/boot/dts/rockchip/rk3368.dtsi にあります

<!-- Source EN PDF p.34, block 286 -->

たとえば、RK3399 を 取ります。

<!-- Source EN PDF p.34, block 287 -->

```text
/* it runs in this frequency only when frequency equals to "opp-hz"listed by
"dmc_opp_table".If the frequency less than "opp-hz", the frequency will getting
higher,otherwise, it exceeds "opp-hz" the upper limited,it will restricted by "opp-hz".It is
different from kernel 3.10 */
dmc_opp_table: opp-table3 {
    compatible = "operating-points-v2";
    opp-200000000 {
        /* When the DDR frequency equals to 200MHz,this voltage is effective;less than
200MHz,running at 200MHz */
        opp-hz = /bits/ 64 <200000000>;
        opp-microvolt = <825000>; //vdd_center voltage
    };
    opp-300000000 {
        opp-hz = /bits/ 64 <300000000>;
        opp-microvolt = <850000>;
    };
    opp-400000000 {
        opp-hz = /bits/ 64 <400000000>;
        opp-microvolt = <850000>;
    };
    opp-528000000 {
        opp-hz = /bits/ 64 <528000000>;
        opp-microvolt = <900000>;
    };
    opp-600000000 {
        opp-hz = /bits/ 64 <600000000>;
        opp-microvolt = <900000>;
    };
    opp-800000000 {
        opp-hz = /bits/ 64 <800000000>;
        opp-microvolt = <900000>;
    };
};
```

<!-- Source EN PDF p.35, block 289 -->

たとえば、RK3368 を 取ります。

<!-- Source EN PDF p.35, block 290 -->

```text
/* it runs in this frequency only when frequency equals to "opp-hz"listed by
"dmc_opp_table".If the frequency less than "opp-hz", the frequency will getting
higher,otherwise, it exceeds "opp-hz" the upper limited,it will restricted by "opp-hz".It is
different from kernel 3.10 */
dmc_opp_table: opp_table2 {
    compatible = "operating-points-v2";
    opp-192000000 {
        /* When the DDR frequency equals to 200MHz,this voltage is effective;less than
200MHz,running at 200MHz */
        opp-hz = /bits/ 64 <192000000>;
        opp-microvolt = <1100000>; //vdd_logic voltage
    };
    opp-300000000 {
        opp-hz = /bits/ 64 <300000000>;
        opp-microvolt = <1100000>;
    };
    opp-396000000 {
        opp-hz = /bits/ 64 <396000000>;
        opp-microvolt = <1100000>;
    };
    opp-528000000 {
        opp-hz = /bits/ 64 <528000000>;
        opp-microvolt = <1100000>;
    };
    opp-600000000 {
        opp-hz = /bits/ 64 <600000000>;
        opp-microvolt = <1100000>;
    };
};
```

<!-- Source EN PDF p.36, block 291 -->

周波数に応じて電圧を変更することができます。周波数電圧テーブルでは指定された周波数以下の電圧が使用されているため、このテーブルの制限周波数を超える追加周波数は適切な電圧と一致せず、DDR が新しい周波数に切り替えることができなくなります。このとき、周波数に応じた周波数－電圧の項目を追加する必要がある。

<!-- Source EN PDF p.36, block 292 -->

カーネル 3.10 では、dts の Node clk_ddr_dvfs_table を検索する必要があります。たとえば、RK3288 SDK は、最後の clk_ddr_dvfs_table が arch/arm/boot/dts/rk3288-tb_8846.dts にあります。

<!-- Source EN PDF p.36, block 293 -->

```text
&clk_ddr_dvfs_table {
    /* This is Frequency-voltage table */
    operating-points = <
        /* KHz uV */
        /* it is show when DDR frequency less than or equals to 200MHz,logic voltage uses
1050mV.Other lines mean the same here */
        200000 1050000
        300000 1050000
        400000 1100000
        533000 1150000
        >;
    ...
    status="okay";
};
```

<!-- Source EN PDF p.36, block 294 -->

周波数に応じて電圧を変更することができます。周波数電圧テーブルでは指定された周波数以下の電圧が使用されているため、このテーブルの制限周波数を超える追加周波数は適切な電圧と一致せず、DDR が新しい周波数に切り替えることができなくなります。このとき、周波数に応じた周波数－電圧の項目を追加する必要がある。

<!-- Source EN PDF p.36, block 295 -->

カーネル3.0では、ファイル borad-\*\*.c で dvfs_ddr_table を変更する必要があります。たとえば、RK3066 SDK の

<!-- Source EN PDF p.36, block 296 -->

borad-\*\*.c は arch/arm/mach-rk30/board-rk30-sdk.c にあります。

<!-- Source EN PDF p.36, block 297 -->

```text
static struct cpufreq_frequency_table dvfs_ddr_table[] = {
    {.frequency = 200 * 1000 + DDR_FREQ_SUSPEND, .index = 1050 * 1000},
    {.frequency = 300 * 1000 + DDR_FREQ_VIDEO, .index = 1050 * 1000},
    {.frequency = 400 * 1000 + DDR_FREQ_NORMAL, .index = 1125 * 1000},
    {.frequency = CPUFREQ_TABLE_END},
};
```

<!-- Source EN PDF p.36, block 298 -->

dvfs_ddr_tableの「.index」は対応電圧で、ここでのユニットはuVです。

<!-- Source EN PDF p.36, block 299 -->

### 1.14 シーン周波数スケーリングのみを残してロード DDR 周波数スケーリングを無効にする方法 {#114-how-to-disable-the-load-ddr-frequency-scaling-with-leaving-only-the-scene-frequency-scaling}

<!-- Source EN PDF p.36, block 300 -->

カーネル4.4以降バージョンでは、dts.For の dmc ノードの auto-freq-en を検索する必要があります。例えば、RK3399 EVB の自動 freq-en は arch/arm64/boot/dts/rockchip/rk3399.dtsi にあります。

<!-- Source EN PDF p.37, block 301 -->

```text
dmc: dmc {
    compatible = "rockchip,rk3399-dmc";
    ...
    auto-min-freq = <400000>;
    /* Set this value to 0 to close the load DDR Frequency scaling with leaving only the
scene frequency scaling */
    auto-freq-en = <0>;
    ...
};
```

<!-- Source EN PDF p.37, block 302 -->

カーネル 3.10 では、dts の Node clk_ddr_dvfs_table を検索する必要があります。たとえば、RK3288 EVB の clk_ddr_dvfs_table は arch/arm/boot/dts/rk3288-tb_8846.dts にあります。

<!-- Source EN PDF p.37, block 303 -->

```text
&clk_ddr_dvfs_table {
    ...
    /* Set this value to 0 to close the load DDR Frequency scaling with leaving only the
scene frequency scaling */
    auto-freq=<0>;
    ...
    status="okay";
};
```

<!-- Source EN PDF p.37, block 304 -->

カーネル 3.0 自体は、負荷周波数のスケーリングをサポートしておらず、ましてやそれを閉じることもできません。

<!-- Source EN PDF p.37, block 305 -->

### 1.15 DDR周波数を修正する方法 {#115-how-to-fix-ddr-frequency}

<!-- Source EN PDF p.37, block 306 -->

コマンドで DDR 周波数を修正してバグを特定したい場合は、次の方法を使用します。

<!-- Source EN PDF p.37, block 307 -->

カーネル 4.4 以降のバージョン:

<!-- Source EN PDF p.37, block 308 -->

利用可能なDDR周波数を取得する: cat /sys/class/devfreq/dmc/available_frequencies

<!-- Source EN PDF p.37, block 309 -->

設定周波数:

<!-- Source EN PDF p.37, block 310 -->

```text
echo userspace > /sys/class/devfreq/dmc/governor
echo 300000000 > /sys/class/devfreq/dmc/min_freq //This line purposes to prevent the frequency to be set lower than "min_freq", cause operation failed.
echo 300000000 > /sys/class/devfreq/dmc/userspace/set_freq
```

<!-- Source EN PDF p.37, block 311 -->

カーネル 3.10:

<!-- Source EN PDF p.37, block 312 -->

カーネルをコンパイルし、"pm_tests"オプションを開く必要があります(メニュー設定 -> システムタイプ -> /sys/pm_tests/サポート )、DDR周波数コマンドの修正は

<!-- Source EN PDF p.37, block 313 -->

```text
echo set clk_ddr 300000000 > /sys/pm_tests/clk_rate
```

<!-- Source EN PDF p.37, block 314 -->

ここでの周波数単位は Hz であり、コマンド パラメータは要件に応じて変更できます。

<!-- Source EN PDF p.37, block 315 -->

上記の方法が実行できない場合は、コードまたは dts を変更するしかありません。

<!-- Source EN PDF p.37, block 316 -->

カーネル4.4以降バージョンでは、上記のメソッドが動作しない場合は、一般的には、Cat /sys/class/devfreq/dmc/available_frequenciesではなく、対象周波数で、対象周波数が異なります。

<!-- Source EN PDF p.38, block 317 -->

この問題を解決する方法は、ボードレベルのdtsファイルを見つけて、dmc_opp_tableでターゲット周波数を追加することです。 例えば、RK3399 EVBボードはアーチ/アーム64 / ブート/ドット/ロックチップ/ rk3399 - opp.dtsiです。 666MHzを追加したいと仮定します。

<!-- Source EN PDF p.38, block 318 -->

```text
dmc_opp_table: opp-table3 {
compatible = "operating-points-v2";
opp-200000000 {
    opp-hz = /bits/ 64 <200000000>;
    opp-microvolt = <825000>;
};
...
opp-666000000 {
    /* When DDR frequency equals to 666MHz,use this voltage */
    opp-hz = /bits/ 64 <666000000>;
    opp-microvolt = <900000>; //vdd_center voltage
};
opp-800000000 {
    opp-hz = /bits/ 64 <800000000>;
    opp-microvolt = <900000>;
};
};
```

<!-- Source EN PDF p.38, block 319 -->

その後、前のコマンドを使用して周波数を修正するだけです。

<!-- Source EN PDF p.38, block 320 -->

電源投入時にコマンドを入力して周波数を固定せず、固定周波数から開始する場合は、以下のように dts を変更します。

<!-- Source EN PDF p.38, block 321 -->

ターゲット周波数を666MHzとします。 例えば、RK3399 EVBボードのdmcノードはarch/arm64/boot/dts/rockchip/rk3399-evb.dtsiにあります。

<!-- Source EN PDF p.38, block 322 -->

```text
/* Here "dfi" status must be "okay", it is due to lagacy code, the dmc node is
restriced by the dfi node. If the "dfi" node is disabled, it will also invalidate the
dmc node. So it is best to keep the status of the "dfi" node consistent with dmc */
&dfi {
    status = "okay";
};
&dmc {
status = "okay";
...
system-status-freq = <
    /*system status freq(KHz)*/
    SYS_STATUS_NORMAL 666000
    /* Remove the rest scenario */
    /*
    SYS_STATUS_REBOOT 528000
    SYS_STATUS_SUSPEND 200000
    SYS_STATUS_VIDEO_1080P 200000
    SYS_STATUS_VIDEO_4K 600000
    SYS_STATUS_VIDEO_4K_10B 800000
    SYS_STATUS_PERFORMANCE 800000
    SYS_STATUS_BOOST 400000
    SYS_STATUS_DUALVIEW 600000
    SYS_STATUS_ISP 600000
    */
>;
...
auto-min-freq = <666000>;
/* The value of "auto-freq-en" shall be 0 to disable load DDR Frequency scaling */
auto-freq-en = <0>;
};
```

<!-- Source EN PDF p.39, block 324 -->

カーネル 3.10 の場合、ノード clk_ddr_dvfs_table を見つける必要があります。たとえば、RK3288 SDK の clk_ddr_dvfs_table は arch/arm/boot/dts/rk3288-tb_8846.dts にあります。

<!-- Source EN PDF p.39, block 325 -->

```text
&clk_ddr_dvfs_table {
    operating-points = <
        /* KHz uV */
        /* step 3,if the target frequency exceeds the maximun of this table,you shall add
the voltage table corresponding to the target frequency */
        200000 1050000
        300000 1050000
        400000 1100000
        533000 1150000
        >;
    freq-table = <
        /*status freq(KHz)*/
        /* step 2, Comment out the other scenario,keep "SYS_STATUS_NORMAL" and define it to
you target frequency, for example you need 400MHz as below */
        SYS_STATUS_NORMAL 400000
        /*
        SYS_STATUS_SUSPEND 200000
        SYS_STATUS_VIDEO_1080P 240000
        SYS_STATUS_VIDEO_4K 400000
        SYS_STATUS_VIDEO_4K_60FPS 400000
        SYS_STATUS_PERFORMANCE 528000
        SYS_STATUS_DUALVIEW 400000
        SYS_STATUS_BOOST 324000
        SYS_STATUS_ISP 400000
        */
        >;
    bd-freq-table = <
        /* bandwidth freq */
        5000 800000
        3500 456000
        2600 396000
        2000 324000
    >;
    auto-freq-table = <
        240000
        324000
        396000
        528000
        >;
    /* setp 1，set 0 to disable load DDR Frequency scaling */
    auto-freq=<0>;
    /*
     * 0: use standard flow
     * 1: vop dclk never divided
     * 2: vop dclk always divided
     */
    vop-dclk-mode = <0>;
    status="okay";
};
```

<!-- Source EN PDF p.40, block 327 -->

わずか 3 ステップで周波数ファームウェアの修正を完了できます。

<!-- Source EN PDF p.40, block 328 -->

1\。負荷周波数部分は0に設定する必要があります。

<!-- Source EN PDF p.40, block 329 -->

. . 他のシナリオをコメントアウトし、「SYS_STATUS_NORMAL」をキープして、ターゲット周波数に定義します

<!-- Source EN PDF p.40, block 330 -->

3\。ターゲット周波数がこのテーブルの最大値を超える場合は、ターゲット周波数に対応する電圧テーブルを追加する必要があります。

<!-- Source EN PDF p.40, block 331 -->

カーネル3.0では、borad-\*\*.cでdvfs_ddr_tableを変更する必要があります。 例えば、RK3066 SDK の borad-\*\*.c は arch/arm/mach-rk30/board-rk30-sdk.c にあります

<!-- Source EN PDF p.40, block 332 -->

```text
static struct cpufreq_frequency_table dvfs_ddr_table[] = {
    /* */
    /* step 1. Comment out the other scene with leaving "DDR_FREQ_NORMAL" only */
    //{.frequency = 200 * 1000 + DDR_FREQ_SUSPEND, .index = 1050 * 1000},
    //{.frequency = 300 * 1000 + DDR_FREQ_VIDEO, .index = 1050 * 1000},
    /* step 2, Define "DDR_FREQ_NORMAL" to your target frequency,meanwhile pay attention to
whether the voltage match the frequency or not */
    {.frequency = 400 * 1000 + DDR_FREQ_NORMAL, .index = 1125 * 1000},
    {.frequency = CPUFREQ_TABLE_END},
};
```

<!-- Source EN PDF p.40, block 333 -->

わずか 2 ステップで周波数ファームウェアの修正を完了できます。

<!-- Source EN PDF p.40, block 334 -->

1 円 「DDR_FREQ_NORMAL」を離れるほかのシーンをコメントアウト

<!-- Source EN PDF p.40, block 335 -->

. . ターゲット頻度に「DDR_FREQ_NORMAL」を定義して下さい、その間電圧が頻度に一致するか、またはないかどうかに注意を払います

<!-- Source EN PDF p.40, block 336 -->

### 1.16 DDR 帯域幅使用率を取得する方法 {#116-how-to-get-the-ddr-bandwidth-utilization}

<!-- Source EN PDF p.40, block 337 -->

カーネル 4.4 以降のバージョンでは、DDR 帯域幅全体の使用率を表示できるコマンドが提供されています。

<!-- Source EN PDF p.40, block 338 -->

```text
rk3288:/sys/class/devfreq/dmc # cat load
11@396000000Hz
```

<!-- Source EN PDF p.40, block 339 -->

「11」 DDR の現在の帯域幅使用率が 11% であることを示します。

<!-- Source EN PDF p.40, block 340 -->

Rockchip は、DDR 帯域幅の監視専用の実行可能ファイルも提供しています。詳細については、「Rockchip DDR 帯域幅ツールの説明」の章を参照してください。

<!-- Source EN PDF p.41, block 341 -->

### 1.17 DDR の信頼性をテストする方法 {#117-how-to-test-the-reliability-of-ddr}

<!-- Source EN PDF p.41, block 342 -->

「DDR検証プロセス」のドキュメントを参照してください。

<!-- Source EN PDF p.41, block 343 -->

### 1.18 DDR の最大動作周波数の確認方法 {#118-how-to-check-the-maximum-working-frequency-of-ddr}

<!-- Source EN PDF p.41, block 344 -->

1\。 Add the frequency-voltage table to the corresponding frequency first, if you don't know how to ,please see the chapter "How to Modify DDR Frequency" and "How to Modify the Voltage Corresponding to A Certain DDR Frequency".

<!-- Source EN PDF p.41, block 345 -->

2\。アイ ダイアグラム ツールを提供するプラットフォームのアイ ダイアグラムを確認するには、「Rockchip DDR DQ アイ ツール ガイド」の章を参照してください。

<!-- Source EN PDF p.41, block 346 -->

3\。 Google StressApptest を高頻度から低頻度まで実行し、エラーが発生した場合は、頻度を下げて再度実行します。エラーは発生しないため、さらに長時間実行できます。それでも正常に動作する場合は、次のステップに進みます。

<!-- Source EN PDF p.41, block 347 -->

https://redmine.rock-chips.com/documents/49 -> DDR関連information_VerX.XX.7z -> DDR粒子verification_DDRテストリソースファイル-> static_stressapptest 使い方の詳細については、「Guide_DDR_Verification_Process」の章を参照してください。

<!-- Source EN PDF p.41, block 348 -->

4\。前のステップで最高周波数がおおよそ判明しました。次に、memtester を実行します。同様に、エラーが発生した場合は、頻度を下げて再度実行してください。エラーが出ず、しばらく実行しても問題なく動作する場合は、最高周波数点を確認できます。

<!-- Source EN PDF p.41, block 349 -->

memtesterはhttps://redmine.rock-chips.com/documents/49 -> DDR関連information_VerX.XX.7z -> DDR粒子verification_DDRテストリソースファイル-> static_memtester 使い方の詳細については、「Guide_DDR_Verification_Process」の章を参照してください。

<!-- Source EN PDF p.41, block 350 -->

「Google StressApptest」は大まかなプロセスですが、エラーをすぐに報告できます。また、「 memtester 」はより慎重であるため、エラーの報告が遅くなります。ただし、「memtester」は主に信号テスト用であり、「googletressapptest」では足りない部分をカバーできます。

<!-- Source EN PDF p.41, block 351 -->

どうやら、上記の方法はすべて、最大周波数を迅速に取得するために使用されていたソフトウェアテストに基づいているようです。実際の DDR SI が、信号の測定と書き込みテストに必要な最大周波数で JEDEC 規格を満たすことができるかどうかはわかりません。

<!-- Source EN PDF p.41, block 352 -->

### 1.19 セルフリフレッシュモードにおけるDDRの判定方法 {#119-how-to-judge-ddr-in-self-refresh-mode}

<!-- Source EN PDF p.41, block 353 -->

これは CKE 信号を測定することで判断でき、非常に高い帯域幅を持つオシロスコープは必要ありません。

<!-- Source EN PDF p.41, block 354 -->

| CKE 状態 | 説明 |
|---|---|
| 低レベル (時間>7.8us) | セルフリフレッシュ状態 |
| ハイレベル | 正常な状態で |

<!-- Source EN PDF p.42, block 355 -->

測定された CKE が Low 期間と High 期間の場合、上記の表と同様に考えることができます。つまり、セルフリフレッシュ モードに入り、しばらくすると通常の状態に戻ります。

<!-- Source EN PDF p.42, block 356 -->

注: パワーダウン状態でも CKE が低いため、CKE が Low の時間はセルフリフレッシュに入る前に 7.8 us より長くなければなりませんが、その時間は 7.8 us 未満です。混同しないでください。

<!-- Source EN PDF p.42, block 357 -->

### 1.20 オートパワーダウンモードにおけるDDRの判定方法 {#120-how-to-judge-ddr-in-auto-power-down-mode}

<!-- Source EN PDF p.42, block 358 -->

これは CKE 信号を測定することで判断でき、非常に高い帯域幅を持つオシロスコープは必要ありません。

<!-- Source EN PDF p.42, block 359 -->

| CKE 状態 | 説明 |
|---|---|
| 低レベル (時間<7.8us) | パワーダウン状態にある |
| ハイレベル | 正常な状態で |

<!-- Source EN PDF p.42, block 360 -->

自動出力モードでは、測定されたCKEの状態は7.8us (DDR3/DDR4)または3.9us (LPDDR2/LPDDR3/LPDDR4)および短時間のための高いのために低レベルを、それからループのための7.8usか3.9usのための低レベルに入ります。

<!-- Source EN PDF p.42, block 361 -->

注:CKEが低い場合の時間は、7.8 us (DDR3/DDR4)、3.9us (LPDDR2/LPDDR3/LPDDR4)よりより少しでなければなりません。

<!-- Source EN PDF p.42, block 362 -->

### 1.21 セルフリフレッシュモードとパワーダウンモードを無効にする {#121-disable-self-refresh-and-power-down-modes}

<!-- Source EN PDF p.42, block 363 -->

すべての DDR チップには、セルフリフレッシュやパワーダウンなどの基本的な省電力機能があります。これらの機能は、電力を節約するためにソフトウェアでも有効になります。 DDR がアイドル状態の場合、アイドル時間に応じてセルフリフレッシュ モードまたはパワーダウン モードに入ります。

<!-- Source EN PDF p.42, block 364 -->

一部のお客様は省電力機能を必要としません。または、パフォーマンスだけを気にし、消費電力は気にしません。または、DDR チップのセルフリフレッシュまたはパワーダウン機能に問題があります。これらの省電力モードは、次の方法で無効にすることができます。

<!-- Source EN PDF p.42, block 365 -->

下の図でsr_idleの値を設定し、DDRチップがDDRアイドル時間に応じてセルフリフレッシュできるようにする機能を無効にします。

<!-- Source EN PDF p.42, block 366 -->

![ソース技術図 — PDF 42](/docs/rockchip-ddr/assets/en-p42-figure1.webp)

編集可能なスクリーンショットの転写 (元のフィールドと値):

| パラメータ | 値 | 有効範囲 | ユニット | 説明 |
|---|---|---|---|---|
| UART ID | 2 |  | — | UART ID; 0xf は UART 出力を無効にします |
| uart iomux | 0 |  | — | UART IOMUX |
| UARTボーレート | 1500000 |  | bps | 115200 または 1500000 をサポート |
| sr_idle | 93 | 0-1023 | 32clk | セルフ リフレッシュ前のアイドル DRAM クロック サイクル。 0 は無効になります |
| pd_idle | 13 | 0-127 | 32clk | パワーダウン前のアイドル状態の DRAM クロック サイクル。 0 は無効になります |

<!-- Source EN PDF p.42, block 367 -->

下記の図でpd_idleの値を設定し、DDRチップが入力できるようにする機能を無効にします。

<!-- Source EN PDF p.42, block 368 -->

DDR アイドル時間に応じてパワーダウンします。

<!-- Source EN PDF p.43, block 369 -->

![ソース技術図 - PDF 43](/docs/rockchip-ddr/assets/en-p43-figure1.webp)

編集可能なスクリーンショットの転写 (元のフィールドと値):

| パラメータ | 値 | 有効範囲 | ユニット | 説明 |
|---|---|---|---|---|
| UART ID | 2 |  | — | UART ID; 0xf は UART 出力を無効にします |
| uart iomux | 0 |  | — | UART IOMUX |
| UARTボーレート | 1500000 |  | bps | 115200 または 1500000 をサポート |
| sr_idle | 93 | 0-1023 | 32clk | セルフ リフレッシュ前のアイドル DRAM クロック サイクル。 0 は無効になります |
| pd_idle | 13 | 0-127 | 32clk | パワーダウン前のアイドル状態の DRAM クロック サイクル。 0 は無効になります |

<!-- Source EN PDF p.43, block 370 -->

### 1.22 DQ/DQS/CA/CLK のデスキュー調整方法 {#122-how-to-adjust-the-de-skew-of-dqdqscaclk}

<!-- Source EN PDF p.43, block 371 -->

主にハードウェア PCB 内の DDR 配線の長さが異なるため、スキューを調整して、同じ長さの DDR 配線と同様の効果を達成できます。スキュー機能は、DDR PHY 内の信号線上に直列に接続された遅延ユニットです。各信号線の遅延は、スキューレジスタを介して各信号線に直列に接続される遅延ユニットの数を制御することで変更できます。

<!-- Source EN PDF p.43, block 372 -->

#### 1.22.1 カーネルでのデスキューの調整 {#1221-adjusting-the-de-skew-in-kernel}

<!-- Source EN PDF p.43, block 373 -->

カーネルのデスキューを変更する RK322Xh/RK3328 のサポートのみ。この方法は、dts を変更します。

<!-- Source EN PDF p.43, block 374 -->

破片のタイプ: RK322xh、RK3328

<!-- Source EN PDF p.43, block 375 -->

コードの場所:

<!-- Source EN PDF p.43, block 376 -->

```text
arch/arm64/boot/dts/rk322xh-dram-default-timing.dtsi
```

<!-- Source EN PDF p.43, block 377 -->

```text
arch/arm64/boot/dts/rk322xh-dram-2layer-timing.dtsi
```

<!-- Source EN PDF p.43, block 378 -->

お客様が上記のファイルを新しいファイルに置き換える場合は、新しいファイルを変更してください。

<!-- Source EN PDF p.43, block 379 -->

変更方法:

<!-- Source EN PDF p.43, block 380 -->

リリースされたツール「デスキュー自動スキャンツール」の結果に従って、「mid」値を選択し、対応する dts 定義に追加します。

<!-- Source EN PDF p.43, block 381 -->

「3228Hデスキュー自動スキャンツール説明書.pdf」に従って「デスキュー自動スキャンツール」を使用してください。

<!-- Source EN PDF p.43, block 382 -->

#### 1.22.2 ローダーでのデスキューの調整 {#1222-adjusting-the-de-skew-in-loader}

<!-- Source EN PDF p.43, block 383 -->

ローダーのde-skewを変更するRK3308サポートのみ。

<!-- Source EN PDF p.43, block 384 -->

破片のタイプ: RK3308

<!-- Source EN PDF p.43, block 385 -->

必要書類:

<!-- Source EN PDF p.43, block 386 -->

卓上自動スキャンツール、3308_deskew.exe、RK3308_DDRXPXXXXXX_Template_VXX_de-skew.txt、rk3308_ddr_XXXMHz_uartX_mX_vX.XX.bin

<!-- Source EN PDF p.43, block 387 -->

変更方法:

<!-- Source EN PDF p.44, block 388 -->

リリースされたツール「デスクトップ自動スキャンツール」の結果によると、 "mid" 値を選択し、RK3308_DDRXPXXXXXX_Template_VXX_de-skew.txt の対応する定義に追加します。 3308_deskew.exe を使用して、rk3308_ddrxpxxxxxx_template_vxx_de-skew.txt から rk3308_ddr_xxxmhz_uartx_mx_vx.xx.bin へのデスクシューの定義を変更します。

<!-- Source EN PDF p.44, block 389 -->

「デスキュー自動スキャンツール使用説明書.pdf」に従って「デスキュー自動スキャンツール」を使用してください。

<!-- Source EN PDF p.44, block 390 -->

### 1.23 U-Boot で DDR ストレス テストを実行する {#123-run-ddr-stress-test-under-u-boot}

<!-- Source EN PDF p.44, block 391 -->

U-Boot では、一般的に使用される 2 つの DDR ストレス テスト プログラム、stressapptest と memtester を移植しました。

<!-- Source EN PDF p.44, block 392 -->

主に次の用途に使用されます。

<!-- Source EN PDF p.44, block 393 -->

カーネルの起動に失敗した場合は、U-Boot で DDR のストレス テストを実行して、DDR の問題を排除します。

<!-- Source EN PDF p.44, block 394 -->

カーネルには、stressapptest または memtester を実行する条件がありません。

<!-- Source EN PDF p.44, block 395 -->

たとえば、カーネル内に不完全なモジュールが多数ある場合、システムが不安定になり、stressapptest や memtester が長時間実行できなくなります。

<!-- Source EN PDF p.44, block 396 -->

より大きな DDR スペースをテストする

<!-- Source EN PDF p.44, block 397 -->

カーネルは、システムの使用状況により、残りの DDR スペースのみをテストできます。 U-Boot でのテストは占有スペースがはるかに少なく、より大きな DDR スペースをテストできます。

<!-- Source EN PDF p.44, block 398 -->

物理アドレス指定テスト

<!-- Source EN PDF p.44, block 399 -->

#### 1.23.1 ストレスアプリテスト {#1231-stressapptest}

<!-- Source EN PDF p.44, block 400 -->

有効にする

<!-- Source EN PDF p.44, block 401 -->

make ARCH=arm64 menuconfig ->コマンドラインインターフェース ->DDRツール ->DDRツールを有効にする

<!-- Source EN PDF p.44, block 402 -->

そして有効にする

<!-- Source EN PDF p.44, block 403 -->

make ARCH=arm64 menuconfig -> コマンドラインインターフェース -> DDRツール -> DDRツールを有効にする -> ddrのstressapptestを有効にする

<!-- Source EN PDF p.44, block 404 -->

U-Boot をコンパイルし、uboot.img をダウンロードします。

<!-- Source EN PDF p.44, block 405 -->

デバイスを再起動します。次のように、PC シリアル ターミナルで、U-Boot がコマンド ライン モードになるまで CTRL+C キーを押し続けます。

<!-- Source EN PDF p.44, block 406 -->

```text
  pclk_top_root 100000 KHz
  aclk_low_top_root 396000 KHz
Net: No ethernet found.
Hit key to stop autoboot('CTRL+C'): 0
=> <INTERRUPT>
=> <INTERRUPT>
```

<!-- Source EN PDF p.44, block 407 -->

「tressapptest -h」と入力し、パラメーターの指示に従ってテストします。

<!-- Source EN PDF p.45, block 408 -->

#### 1.23.2 メムテスター {#1232-memtester}

<!-- Source EN PDF p.45, block 409 -->

有効にする

<!-- Source EN PDF p.45, block 410 -->

make ARCH=arm64 menuconfig ->コマンドラインインターフェース ->DDRツール ->DDRツールを有効にする

<!-- Source EN PDF p.45, block 411 -->

そして有効にする

<!-- Source EN PDF p.45, block 412 -->

make ARCH=arm64 menuconfig -> コマンド ライン インターフェイス -> DDR ツール -> DDR ツールを有効にする -> ddr の memtester を有効にする

<!-- Source EN PDF p.45, block 413 -->

U-Boot をコンパイルし、uboot.img をダウンロードします。

<!-- Source EN PDF p.45, block 414 -->

デバイスを再起動します。次のように、PC シリアル ターミナルで、U-Boot がコマンド ライン モードになるまで CTRL+C キーを押し続けます。

<!-- Source EN PDF p.45, block 415 -->

```text
  pclk_top_root 100000 KHz
  aclk_low_top_root 396000 KHz
Net: No ethernet found.
Hit key to stop autoboot('CTRL+C'): 0
=> <INTERRUPT>
=> <INTERRUPT>
```

<!-- Source EN PDF p.45, block 416 -->

memtester -h と入力し、パラメーターの指示に従ってテストします。

<!-- Source EN PDF p.45, block 417 -->

### 1.24 RK3568 ECC を有効にします。 {#124-enable-rk3568-ecc}

<!-- Source EN PDF p.45, block 418 -->

ECC はエラー訂正コードを指し、DDR ECC は DDR データのエラー チェックと訂正を実行します。

<!-- Source EN PDF p.45, block 419 -->

RK3568は、ECCデータを保存するためのDDRデータチャネルに横にDDRダイを追加したSideBand ECCをサポートしています。

<!-- Source EN PDF p.45, block 420 -->

その ECC には、1 ビットを訂正し、2 ビットのエラーを検出する機能、つまり SEC/DED ECC (単一エラー訂正/二重エラー検出) があります。

<!-- Source EN PDF p.45, block 421 -->

1\. ECCを有効にします: DDR_ECC_DQ0-7がDDRチップを取り付けている限り、ECCは自動的に有効になります。

<!-- Source EN PDF p.45, block 422 -->

2\. DDR_ECC_DQ0-7の機能:ECCの実装は32ビットDQデータ+ 7ビットECCデータです。

<!-- Source EN PDF p.45, block 423 -->

DDR_ECC_DQ0-7は、DQ0-DQ31から計算されたECCデータを格納するために使われます。そのため、追加のDRチップは、DDR_ECC_DQ0-7にETCデータを保存する必要があります。

<!-- Source EN PDF p.45, block 424 -->

3\. 追加DDRチップの要件:DRAMタイプ;行数、列、バンク;すべては、DQ0-31でDDRチップと同じでなければなりません。

<!-- Source EN PDF p.45, block 425 -->

4\。サポートされている DRAM タイプ: すべての DRAM タイプが ECC をサポートしています。

<!-- Source EN PDF p.46, block 426 -->

### 1.25 カーネルでの DDR ECC 情報の取得方法 {#125-how-to-obtain-ddr-ecc-information-in-the-kernel}

<!-- Source EN PDF p.46, block 427 -->

DDR ECC情報は、カーネルのedacアーキテクチャにあります。 RK3568などのDDR ECC機能をサポートするプラットフォームでは、ハードウェアにはDDR ECCが有効になっています(詳細は「Enable RK3568 ECC」の章を参照してください)。 DDR ECC情報を取得するには、まずdtsiでedacモジュールを有効にします。 プラットフォームdtsiがedacノードを持っていない場合は、プラットフォームがサポートされていないことを意味します。

<!-- Source EN PDF p.46, block 428 -->

```text
edac: edac {
    ...
    status = "okay";
};
```

<!-- Source EN PDF p.46, block 429 -->

RK EDAC は次の場所でシステムに登録されます。

<!-- Source EN PDF p.46, block 430 -->

```text
sys/devices/system/edac/mc/mc0
or
sys/bus/edac/devices/mc/mc0/
```

<!-- Source EN PDF p.46, block 431 -->

RK EDAC 名を取得します。

<!-- Source EN PDF p.46, block 432 -->

```text
# cat sys/devices/system/edac/mc/mc0/mc_name
rk_edac_ecc
```

<!-- Source EN PDF p.46, block 433 -->

この起動後に蓄積されたシングルビット訂正可能エラー (ce) の数を取得します。

<!-- Source EN PDF p.46, block 434 -->

```text
# cat sys/devices/system/edac/mc/mc0/ce_count
0
```

<!-- Source EN PDF p.46, block 435 -->

この起動後に蓄積されたマルチビット訂正不能エラー (ue) の数を取得します。

<!-- Source EN PDF p.46, block 436 -->

```text
# cat sys/devices/system/edac/mc/mc0/ue_count
0
```

<!-- Source EN PDF p.46, block 437 -->

システムが再起動すると、カーネルは関連する EDAC モジュールとカウンタを再初期化します。つまり、以前に記録されたエラーの数がクリアされ、カウントが 0 から始まります。

<!-- Source EN PDF p.46, block 438 -->

### 1.26 カーネルに DDR ECC エラーを挿入する方法 {#126-how-to-inject-ddr-ecc-errors-in-the-kernel}

<!-- Source EN PDF p.46, block 439 -->

カーネルに DDR ECC エラーを挿入するには、カーネル内の対応するプラットフォームのデバイス ツリー ソース (DTS) ファイルで「edac」ノードが有効になっていること、およびハードウェアが DDR ECC をサポートしていることを確認する必要があります。

<!-- Source EN PDF p.46, block 440 -->

```text
edac: edac {
        ...
        status = "okay";
    };
```

<!-- Source EN PDF p.47, block 441 -->

システムの起動後、次のノードを使用して、挿入する DDR ECC エラーのタイプを選択できます。

<!-- Source EN PDF p.47, block 442 -->

```text
echo ce > /sys/module/rockchip_edac/parameters/edac_poison_mode
echo ue > /sys/module/rockchip_edac/parameters/edac_poison_mode
```

<!-- Source EN PDF p.47, block 443 -->

edac_poison_mode パラメータは、次の 2 つの値をサポートしています。

<!-- Source EN PDF p.47, block 444 -->

1\。 ce: シングルビットの訂正可能なエラーを挿入します。

<!-- Source EN PDF p.47, block 445 -->

2\。 ue: マルチビットの修正不可能なエラーを挿入します。

<!-- Source EN PDF p.47, block 446 -->

DDR ECC エラーをトリガーするには、次のノードを使用します (ノードにエコーする数によって、トリガーする DDR ECC エラーの量が決まります)。

<!-- Source EN PDF p.47, block 447 -->

```text
echo 10 > /sys/module/rockchip_edac/parameters/rockchip_edac_trigger
```

<!-- Source EN PDF p.47, block 448 -->

注:

<!-- Source EN PDF p.47, block 449 -->

1\。次のエラー メッセージが表示された場合は、EDAC がカーネルで有効になっていること、およびハードウェアが DDR ECC をサポートしていることを確認してください。

<!-- Source EN PDF p.47, block 450 -->

```text
echo 1 > /sys/module/rockchip_edac/parameters/rockchip_edac_trigger
sh: echo: write error: Operation not permitted
```

<!-- Source EN PDF p.47, block 451 -->

2\. マルチビットの不適切なエラー(ue)のデフォルト動作は、システムを再起動することです。 単一ビットの修正可能なエラー(ce)の場合、カーネルのデフォルト応答は警告を記録し、/sys/devices/system/edac/mc0/ce_countのエラーの数を記録することです。

<!-- Source EN PDF p.47, block 452 -->

HAL の DDR ECC エラーを注入するには、ドキュメントの "Rockchip_Developer_Guide_HAL_DDR_ECC" セクションを参照してください。

<!-- Source EN PDF p.47, block 453 -->

### 1.27 DDR メーカー ID の取得方法 {#127-how-to-get-the-ddr-manufacturer-id}

<!-- Source EN PDF p.47, block 454 -->

LPDDRタイプ(LPDDR2、LPDDR3、LPDDR4、LPDDR4X、LPDDR5、LPDDR5Xのような)はメーカーIDを持っていますが、DDRタイプ(DDR2、DDR3、DDR4のような)はメーカーIDを持っていません。

<!-- Source EN PDF p.47, block 455 -->

#### 1.27.1 カーネルを介した dmcdbg ノード {#1271-dmcdbg-node-through-kernel}

<!-- Source EN PDF p.47, block 456 -->

次のプラットフォームは、proc/dmcdbg/dmcinfo を介した DDR メーカー ID の取得をサポートしています。

<!-- Source EN PDF p.47, block 457 -->

RK3566

<!-- Source EN PDF p.47, block 458 -->

RK3568

<!-- Source EN PDF p.47, block 459 -->

RK3326

<!-- Source EN PDF p.47, block 460 -->

RK3326S

<!-- Source EN PDF p.47, block 461 -->

最初に、対応するプラットフォームdtsi上でdmcdbgノードを有効にする必要があります(ノードが存在しない場合、このプラットフォームはサポートしていません)。例えば、RK356X、arch/arm64/boot/dts/rockchip/rk3568.dtsiファイルでは、dmcdbgノードを有効にします。

<!-- Source EN PDF p.48, block 462 -->

```text
dmcdbg: dmcdbg {
    compatible = "rockchip,rk3568-dmcdbg";
    status = "okay";
};
```

<!-- Source EN PDF p.48, block 463 -->

再コンパイル後、カーネル ファームウェアを更新し、ブートします。コマンド cat proc/dmcdbg/dmcinfo を使用して、DDR メーカー ID およびその他の DDR 情報を取得できます。

<!-- Source EN PDF p.48, block 464 -->

```text
console:/ # cat proc/dmcdbg/dmcinfo
DramType: LPDDR4
Dram ID: MR5=0x1,MR6=0x0,MR7=0x1 /* The MR5 is the manufacturer ID, and MR6 and MR7
are the version IDs reserved for the manufacturer definition */
DramCapacity:
CS Count: 1
Bus Width: 32 bit
Column: 10
Bank: 8
CS0_Row: 16
CS1_Row: 0
DieBusWidth: 16 bit
TotalSize: 2048 MB
devfreq/dmc: Enable
governor: dmc_ondemand
cur_freq: 780000000
NOTE:
more information about dmc can get from /sys/class/devfreq/dmc.
```

<!-- Source EN PDF p.48, block 465 -->

#### 1.27.2 ローダーによる情報の出力 {#1272-output-information-through-loader}

<!-- Source EN PDF p.48, block 466 -->

RK3576/RK3588の積込み機の出力は製造業者IDを含んでいます

<!-- Source EN PDF p.48, block 467 -->

```text
DDR ... v1.14
LPDDR5, 2736MHz
channel[0] BW=16 Col=10 Bk=16 CS0 Row=15 CS1 Row=15 CS=2 Die BW=16 Size=2048MB
channel[1] BW=16 Col=10 Bk=16 CS0 Row=15 CS1 Row=15 CS=2 Die BW=16 Size=2048MB
channel[2] BW=16 Col=10 Bk=16 CS0 Row=15 CS1 Row=15 CS=2 Die BW=16 Size=2048MB
channel[3] BW=16 Col=10 Bk=16 CS0 Row=15 CS1 Row=15 CS=2 Die BW=16 Size=2048MB
Manufacturer ID:0xff /* This is the manufacturer ID */
...
change to F0: 2736MHz
out
```

<!-- Source EN PDF p.48, block 468 -->

RK3399の積込み機の出力は製造業者IDを含んでいます

<!-- Source EN PDF p.49, block 469 -->

```text
DDR Version ...
In
channel 0
...
MR5=0xFF /* This is the manufacturer ID */
...
change freq to 416MHz 0,1
Channel 0: LPDDR4,416MHz
Bus Width=32 Col=10 Bank=8 Row=16 CS=1 Die Bus-Width=16 Size=2048MB
Channel 1: LPDDR4,416MHz
Bus Width=32 Col=10 Bank=8 Row=16 CS=1 Die Bus-Width=16 Size=2048MB
...
OUT
```

<!-- Source EN PDF p.49, block 470 -->

#### 1.27.3 注意事項 {#1273-points-to-note}

<!-- Source EN PDF p.49, block 471 -->

次の点に注意してください。

<!-- Source EN PDF p.49, block 472 -->

1\. LPDDRタイプ(LPDDR2、LPDDR3、LPDDR4、LPDDR4X、LPDDR5、LPDDR5Xなどの)のみメーカーID、DDRタイプ(DDR2、DDR3、DDR4など)はメーカーIDを持っていません。

<!-- Source EN PDF p.49, block 473 -->

2\。メーカー ID は、パッケージ化された DDR のブランド情報ではなく、ウェーハのメーカーを示します。なぜなら、多くのDDRベンダーにはウェーハを生産する能力がないからです。

<!-- Source EN PDF p.49, block 474 -->

3\. 包装画面のプリント上のモデル番号は、全てのLPDDRでは取得できません。これは、Nand FlashやeMMCと異なるものです。

<!-- Source EN PDF p.49, block 475 -->

4\. ウエハメーカーIDの解像度は、JEDEC規格のJEP166に準拠しています。

<!-- Source EN PDF p.49, block 476 -->

#### 1.27.4 メーカーIDテーブル {#1274-manufacturer-id-table}

<!-- Source EN PDF p.49, block 477 -->

以下は、このドキュメントが完成した時点での最新のメーカー ID テーブルです。

<!-- Source EN PDF p.49, block 478 -->

今後はアップデートが予定されています。https://www.jedec.orgでJEP166を検索して、最新のメーカーIDテーブルを探し出せます。

<!-- Source EN PDF p.49, block 479 -->

LPDDR2、LPDDR3の製造業者IDのテーブル:

<!-- Source EN PDF p.50, block 480 -->

| MR5 値 | メーカー名 |
|---|---|
| 0x1 | サムスン |
| 0x2 | キマンダ |
| 0x3 | エルピーダ |
| 0x4 | エトロン |
| 0x5 | ナンヤ |
| 0x6 | SKハイニックス |
| 0x7 | モーゼル |
| 0x8 | ウィンボンド |
| 0x9 | ESMT |
| 0xa | ゼンテル |
| 0xb | スパンション |
| 0xc | SST |
| 0xd | ZMOS |
| 0xe | インテル |
| 0x12 | ビーイング Advanced Memory Corp |
| 0x1a | 西安UniIC半導体有限公司 |
| 0x1b | ISSI |
| 0x1c | JSC |
| 0xaa | テザロン |
| 0xc2 | マクロニクス |
| 0xf8 | フィデリックス |
| 0xfc | eveRAM |
| 0xfd | APメモリ |
| 0xfe | ヌモニクス |
| 0xff | ミクロン |

<!-- Source EN PDF p.50, block 481 -->

LPDDR4の製造業者IDのテーブル:

<!-- Source EN PDF p.51, block 482 -->

| MR5 値 | メーカー名 |
|---|---|
| 0x1 | サムスン |
| 0x5 | ナンヤ |
| 0x6 | SKハイニックス |
| 0x8 | ウィンボンド |
| 0x9 | ESMT |
| 0x13 | CXMT |
| 0x1a | 西安UniIC半導体有限公司 |
| 0x1c | JSC |
| 0xf8 | フィデリックス |
| 0xf9 | ウルトラメモリー |
| 0xfd | APメモリ |
| 0xff | ミクロン |

<!-- Source EN PDF p.51, block 483 -->

LPDDR5の製造業者IDのテーブル:

<!-- Source EN PDF p.51, block 484 -->

| MR5 値 | メーカー名 |
|---|---|
| 0x1 | サムスン |
| 0x5 | ナンヤ |
| 0x6 | SKハイニックス |
| 0x8 | ウィンボンド |
| 0x9 | ESMT |
| 0x13 | CXMT |
| 0xe5 | ドシリコン |
| 0xff | ミクロン |

<!-- Source EN PDF p.52, block 485 -->

### 1.28 信号関連の FAQ {#128-signal-related-faqs}

<!-- Source EN PDF p.52, block 486 -->

#### 1.28.1 tINIT3はプロトコルを満たしません {#1281-tinit3-does-not-satisfy-the-protocol}

<!-- Source EN PDF p.52, block 487 -->

理由: Rockchipプラットフォームが DDR 初期化を実行すると、 RESET シグナルは複数の時間をリセットします。そして測定メーカーは、tINIT3 の測定ポイントとして最初の RESET 信号の高レベルを誤って使用しました。そのため、測定された tINIT3 はプロトコルを満たしません。

<!-- Source EN PDF p.52, block 488 -->

正しい測定方法では、最後のRESET信号高レベルは、tINIT3の測定ポイントとして使用されるべきです。 以下に示すように、

<!-- Source EN PDF p.52, block 489 -->

M2 を測定点として使用することはできませんが、M3 を測定点として使用する必要があります。

<!-- Source EN PDF p.52, block 490 -->

![ソース技術図 - PDF 52](/docs/rockchip-ddr/assets/en-p52-figure1.webp)

<!-- Source EN PDF p.52, block 491 -->

#### 1.28.2 DDR ODT を有効にする場合の注意事項 {#1282-note-of-enable-ddr-odt}

<!-- Source EN PDF p.52, block 492 -->

JEDEC規格によると、LPDDR4/LPDDR4Xは800MHzの下のODTを可能にしていません。

<!-- Source EN PDF p.52, block 493 -->

JEDEC規格によると、DDR4は625MHzの下のODTを有効にしない。

<!-- Source EN PDF p.53, block 494 -->

### 1.29 高温リフレッシュレートの問題 {#129-high-temperature-refresh-rate-problem}

<!-- Source EN PDF p.53, block 495 -->

温度が 85°C より高い場合、DDR は 2 倍のレートでリフレッシュする必要があります。

<!-- Source EN PDF p.53, block 496 -->

この要件は、産業用および自動車用の標準製品では特別な注意を必要とします。

<!-- Source EN PDF p.53, block 497 -->

Rockchip プラットフォームには、リフレッシュ レートを 2 倍にする次の方法があります。

<!-- Source EN PDF p.53, block 498 -->

LPDDR4、LPDDR4X、LPDDR5、およびLPDDR5Xは温度に基づいて、必要なリフレッシュ レートを MR4 を通して示すことができる独自の温度センサーを持っています。一部のRockchip プラットフォームは、自動温度の軽減機能のセットを実装し、それ故意に呼びます。リフレッシュ レートは、DDR が提供した MR4 情報に基づいて自動的に調整することができます。これにより、速度と温度の調整が可能になります。

<!-- Source EN PDF p.53, block 499 -->

LPDDR3は、ハードウェアの理由や、二重のリフレッシュレートを強制的に使用しているため、デレート機能をサポートしていません。

<!-- Source EN PDF p.53, block 500 -->

DDR3 および DDR4 では、温度センサーがないので、必要なリフレッシュレートを記述するために MR4 の機能を持っていません。 変形はできません。 このタイプの DDR ダイは、強制的なダブルリフレッシュレートが必要です。

<!-- Source EN PDF p.53, block 501 -->

お客様がDDRビンのext_temp_refを2倍のリフレッシュレートに変更することができます

<!-- Source EN PDF p.53, block 502 -->

![ソース技術図 - PDF 53](/docs/rockchip-ddr/assets/en-p53-figure1.webp)

編集可能なスクリーンショットの転写 (元のフィールドと値):

| パラメータ | 値 | 有効範囲 | ユニット | 説明 |
|---|---|---|---|---|
| ext_temp_ref | 0 |  | — | 0: コード決定 (通常チップの場合は 1x、3568M/3568J の場合は 2x)。 1: 2x リフレッシュを修正。 2: 4x リフレッシュを修正。 3: 1x リフレッシュを修正 |

<!-- Source EN PDF p.53, block 503 -->

変更方法については、「DDR bin ファイルの変更」の章を参照してください。

<!-- Source EN PDF p.53, block 504 -->

注: Rockchip の産業用チップ、自動車用チップ、および幅広い温度対応チップはすべてリフレッシュ レートが変更されており、このツールを使用して自分でリフレッシュ レートを 2 倍にする必要はありません。

<!-- Source EN PDF p.53, block 505 -->

ツール内での固定2x/4x/1xリフレッシュの対応関係は以下の通りです。

<!-- Source EN PDF p.53, block 506 -->

| ext_temp_ref | DDR2/DDR3/DDR4 | LPDDR3/LPDDR4/LPDDR4x/LPDDR5 |
|---|---|---|
| 1x リフレッシュを修正 | tREFI=7.8us | tREFI=3.9us |
| 2x リフレッシュを修正 | tREFI=3.9us | tREFI=1.95us |
| 4x リフレッシュを修正 | tREFI=1.95us | tREFI=0.975us |

<!-- Source EN PDF p.53, block 507 -->

産業用チップ、車載用チップ、および幅広い温度対応チップではない従来のプラットフォームでは、ディレート機能が有効になっている DRAM を除き、デフォルトで 1x のリフレッシュ レートが使用されます。

<!-- Source EN PDF p.53, block 508 -->

現在の Rockchip の産業用チップ、車載用チップ、および幅広い温度チップの処理方法と DDR bin バージョンの要件は次のとおりです。

<!-- Source EN PDF p.54, block 509 -->

| プラットフォーム | DDRタイプ | 処理方法とDDR binのバージョン要件 |
|---|---|---|
| RK3308J/M RK3308K RK3308GK | DDR のすべての種類 | rk3308_ddr_XXXMHz_uartX_mX_v1.26.bin とそれ以降のバージョンのデフォルトは 4x のリフレッシュ (つまり、. 0.25x tREFIの |
| RK3568J/M | LPDDR3 DDR3 DDR4 | rk3568_ddr_XXXXMHz_v1.16.bin とそれ以降のバージョンのデフォルトは 2x 更新 (i.e.e.) です。 0.5x tREFIの |
| RK3568J/M | LPDDR4 LPDDR4X | rk3568_ddr_XXXXMHz_v1.18.bin とそれ以降のバージョンでデフォルトでデレート機能を有効にします |
| RK3588J/M | LPDDR4 LPDDR4X LPDDR5 LPDDR5X | rk3588_ddr_XXXXMHz_v1.13.bin とそれ以降のバージョンでデフォルトでデレート機能を有効にします |
| RV1126K | DDR のすべての種類 | rv1126_ddr_XXXXMHz_v1.03.bin とそれ以降のバージョンのデフォルトは 2x 更新 (i.e.e.) です。 0.5x tREFIの |

<!-- Source EN PDF p.54, block 510 -->

デフォルトの DDR ビンを備えたプラットフォームでは、次のようにディレート機能が有効になっています。

<!-- Source EN PDF p.54, block 511 -->

| プラットフォーム | DDRタイプ | 処理方法とDDR binのバージョン要件 |
|---|---|---|
| RK3528 | LPDDR4 LPDDR4X | rk3528_ddr_XXXXMHz_v1.07.bin または rk3528_ddr_XXXXMHz_2L_PCB_v1.07.bin またはrk3528_ddr_XXXXMHz_4BIT_PCB_v1.07.bin` 以降バージョンを使用して、デフォルトでデレート機能を有効にします |
| RK3562 | LPDDR4 LPDDR4X | rk3562_ddr_XXXXMHz_v1.05.bin orrk3562_ddr_XXXXMHz_ultra_v1.05.bin およびそれ以降のバージョンを使用して、デフォルトでデレート機能を有効にします |
| RK3568 | LPDDR4 LPDDR4X | rk3568_ddr_XXXXMHz_v1.18.bin とそれ以降のバージョンでデフォルトでデレート機能を有効にします |
| RK3576 | LPDDR4 LPDDR4X LPDDR5 LPDDR5X | rk3576_ddr_XXXXMHz_v1.00.bin とそれ以降のバージョンでデフォルトでデレート機能を有効にします |
| RK3588 | LPDDR4 LPDDR4X LPDDR5 LPDDR5X | rk3588_ddr_XXXXMHz_v1.13.bin とそれ以降のバージョンでデフォルトでデレート機能を有効にします |

<!-- Source EN PDF p.55, block 512 -->

## 2. . 第2章 DDRトラブルシューティングガイド {#2-chapter-2-ddr-troubleshooting-guide}

<!-- Source EN PDF p.55, block 513 -->

### 2.1 DDRの問題かどうかの確認方法 {#21-how-to-confirm-whether-it-is-a-ddr-problem}

<!-- Source EN PDF p.55, block 514 -->

1 円 UARTログを見る

<!-- Source EN PDF p.55, block 515 -->

1\。 UART ログがローダーの DDR 初期化部分のエラーを報告する場合、それは DDR の問題であると考えられます。

<!-- Source EN PDF p.55, block 516 -->

2\。ローダのDDR初期化部ログのDDR容量の行、列、バンク、DRAMタイプ、バス幅の情報が正しいか確認してください。情報が間違っていると、DDR の問題が発生する可能性があります。

<!-- Source EN PDF p.55, block 517 -->

3\。 UART ログがシステム内のパニックである場合は、パニック アドレスが一貫しているかどうかを確認するために数回試してください。一貫性がある場合、基本的には DDR の問題ではありません。それらが矛盾している場合は、DDR の問題または電源の完全性の問題である可能性があります。

<!-- Source EN PDF p.55, block 518 -->

2\。表示が正常か確認してください。表示に異常がある場合は、DDR の問題である可能性があります。

<!-- Source EN PDF p.55, block 519 -->

3\。スクリーニングテストを実行します。

<!-- Source EN PDF p.55, block 520 -->

1\。 ARM GPU の周波数を下げ、固定周波数で電圧を適切に上げます。機能する場合は、DDR の問題ではありません。基本的には電源の問題であることが確認できます。

<!-- Source EN PDF p.55, block 521 -->

2\。 DDR 周波数スケーリング機能をオフにします。機能する場合、問題は DDR 周波数スケーリングによって引き起こされている可能性があります。

<!-- Source EN PDF p.55, block 522 -->

3\。 DDR 周波数を安全な周波数 (324M など) に下げます。正常に動作する場合は、DDR 信号品質に問題がある可能性が高くなります。

<!-- Source EN PDF p.55, block 523 -->

### 2.2 DDR 問題の主な原因のいくつか {#22-several-main-causes-of-ddr-problems}

<!-- Source EN PDF p.55, block 524 -->

1 円 電源の問題:

<!-- Source EN PDF p.55, block 525 -->

1\。レイアウト上のコンデンサが十分ではない、コンデンサがチップから離れすぎている、コンデンサの配置が不合理である。

<!-- Source EN PDF p.55, block 526 -->

2\。電力フィードバック ループは、必要に応じて端から PMU/DC-DC 端に戻されません。

<!-- Source EN PDF p.55, block 527 -->

3\。銅が RK レイアウト ルールに従って処理されているかどうかを確認します。

<!-- Source EN PDF p.55, block 528 -->

4\。 LQFP パッケージ チップの直下の GND は、良好な接地を確保するために錫メッキする必要があります。そうしないと、チップの内部電源品質と熱放散に影響します。

<!-- Source EN PDF p.55, block 529 -->

. . 信号の完全性の問題:

<!-- Source EN PDF p.55, block 530 -->

1\。 PCB 上の不均等な長さのトレース。一部の RK プラットフォームにはさまざまな読み取り/書き込みトレーニングがなく、トレースの長さが不均等であると、DDR セットアップ/ホールド時間が直接犠牲になります。

<!-- Source EN PDF p.55, block 531 -->

2\。行間が狭すぎます。線間隔が狭すぎると、重大なクロストークの問題が発生します。

<!-- Source EN PDF p.55, block 532 -->

3\. . T型トポロジーの枝は、非等しい長さです。 不等な長さの枝はなります

<!-- Source EN PDF p.56, block 533 -->

信号エッジを劣化させ、エッジを非単調にします。

<!-- Source EN PDF p.56, block 534 -->

4\。信号参照層ループの不完全さ。銅が適用される場合、ギャップの設定が大きすぎるため、ビアがリファレンス層を直接切断することになり、信号の完全性の問題が発生します。

<!-- Source EN PDF p.56, block 535 -->

3\. . DRAMの部品の欠陥:

<!-- Source EN PDF p.56, block 536 -->

1\。一部のホワイトブランドはテストされておらず、工場で排除される可能性があるため、歩留まりは保証できません。

<!-- Source EN PDF p.56, block 537 -->

2\。ホワイトブランドによってはドライバーのインピーダンスが弱い場合があります。

<!-- Source EN PDF p.56, block 538 -->

3\. Hynix 4Gb Cは、H5TQ4G63CFRのようなDDR3を、カーネル3.10の初期コードは、使用することができる前にパッチを当てる必要があります死にます。

<!-- Source EN PDF p.56, block 539 -->

### 2.3 DDR 問題を解決するいくつかの方法 {#23-some-methods-to-solve-ddr-problems}

<!-- Source EN PDF p.56, block 540 -->

DDRの問題を解決する一般的な方法は、パターンを見つけて、特定の周波数でフリーズするか、スリープから目覚めた後のフリーズはスリープ時間に関係があるかどうかなど、フリーズのパターンを見つけることです。周波数を固定する、別の周波数を試す、電圧を上げる、駆動強度を変更するなど、さまざまな方法を試して可能性を1つずつ確認し、問題の範囲を絞り込みます。

<!-- Source EN PDF p.56, block 541 -->

1 円 DDR初期化中にエラーログ

<!-- Source EN PDF p.56, block 542 -->

1\。 「rd addr 0x... = 0x...」、「16bit error!!!」、「不明なデバイス」、これは基本的にはんだ付けの問題です。 「Rockchip Platform DDR Test Tool」を使用してはんだ付けの問題をチェックし、問題を直接見つけることができます。

<!-- Source EN PDF p.56, block 543 -->

2\。 768MB、1.5GB、3GB などの一部の DRAM 容量が 2 のべき乗ではない場合や、その他の特殊な DRAM では、コードの一部のバージョンに互換性がない可能性があります。最新のローダーにアップデートできます。それでも異常がある場合は、DDR 関連のエンジニアに連絡して分析してもらうことができます。

<!-- Source EN PDF p.56, block 544 -->

3\。 DDR ローダーで報告されるエラーのほとんどは、はんだ付けの問題です。 DDRテストツールのはんだ付け特別オプションを使用して、対応する容量のテスト項目を選択してテスト解析を試すことができます。

<!-- Source EN PDF p.56, block 545 -->

2\。ローダーのDDR初期化部ログのDDR容量の行、列、バンク、ビット幅、DRAMタイプの情報が正しいか確認してください。

<!-- Source EN PDF p.56, block 546 -->

以下の図に示すように、1 行目は DDR コードのバージョン、3 行目は DDR 周波数、4 行目は DDR タイプ、5 行目は左から右に DRAM バス幅、列番号、バンク番号、行番号、チップ セレクト番号、ダイ バス幅、総容量です。 7 行目の「OUT」が表示されたら、DDR の初期化が成功して終了したことを示します。以下は、usbplug または miniloader によって出力されるログです。 Die Bus-Width が実際より大きい場合は問題ありませんが、実際より小さい場合はクラッシュの原因となります。

<!-- Source EN PDF p.56, block 547 -->

![ソース技術図 - PDF 56](/docs/rockchip-ddr/assets/en-p56-figure1.webp)

編集可能なスクリーンショットの転写 (元のフィールドと値):

```text
DDR Version V1.06 20171026
In
300MHz
DDR3
Bus Width=32 Col=10 Bank=8 Row=15 CS=2 Die Bus-Width=16 Size=2048MB
mach:14
OUT
Boot1 Release Time: 2017-06-12, version: 2.37
```

<!-- Source EN PDF p.56, block 548 -->

3\。表示が正常か確認してください。

<!-- Source EN PDF p.56, block 549 -->

システムがクラッシュすると、CPU は停止しますが、VOP は依然として DDR からデータを繰り返しフェッチします。

<!-- Source EN PDF p.57, block 550 -->

そしてそれを画面に表示します。したがって、システムがクラッシュした場合、表示を直接観察して、その時点での DDR のステータスを事前に判断できます。

<!-- Source EN PDF p.57, block 551 -->

1\。表示が正常であれば、DDR に正常にアクセスできていることになりますが、DDR が原因で例外が発生していないわけではありません。

<!-- Source EN PDF p.57, block 552 -->

2\。表示に異常がある場合。

<!-- Source EN PDF p.57, block 553 -->

以下の図に示すように、DDR 周波数切り替えプロセスがクラッシュし、DDR にアクセスできなくなる可能性があります。この時点で、周波数を修正してみることができます。または、電源に問題があり、DDR コントローラーのロジック異常が発生している可能性があります。

<!-- Source EN PDF p.57, block 554 -->

![ソース技術図 - PDF 57](/docs/rockchip-ddr/assets/en-p57-figure1.webp)

<!-- Source EN PDF p.57, block 555 -->

下の図のように。 PCBレイアウトの欠陥は、DDR3 DLLがロック解除する電力完全性および信号完全性の問題を引き起こします。 VCC_DDRに1.6Vまたはdllバイパスを増加させることを検討してみてください。

<!-- Source EN PDF p.58, block 556 -->

![ソース技術図 - PDF 58](/docs/rockchip-ddr/assets/en-p58-figure1.webp)

<!-- Source EN PDF p.58, block 557 -->

4 円 電源問題かどうかチェック

<!-- Source EN PDF p.58, block 558 -->

1\。 CPU/GPU を低い周波数に修正し、アーム/ロジック電圧を上げます。改善がある場合は、電源の問題である可能性があります。

<!-- Source EN PDF p.58, block 559 -->

2\。レイアウトを見直して、電源に問題がないか確認してください。

<!-- Source EN PDF p.58, block 560 -->

3\。電源リップルを測定します。

<!-- Source EN PDF p.58, block 561 -->

5 円 シグナルの整合性の問題がある場合にチェック

<!-- Source EN PDF p.58, block 562 -->

1\。 DDR 周波数を下げます。改善がある場合は、信号の完全性の問題である可能性があります。

<!-- Source EN PDF p.58, block 563 -->

2\。レイアウト ファイルとガーバー ファイルを確認して、配線が適切であるかどうか、および参照レイヤーが完全であるかどうかを確認します。

<!-- Source EN PDF p.58, block 564 -->

3\。ドライブ強度/ODT を適切に増減して、改善があるかどうかを確認します。

<!-- Source EN PDF p.58, block 565 -->

4\。 RZQの抵抗値を変更して改善するか確認してください。ドライブ強度を高めるために RZQ を減らすか削除する必要がある 220ball lpddr3 がいくつかありました。

<!-- Source EN PDF p.58, block 566 -->

6 円 白いブランド

<!-- Source EN PDF p.58, block 567 -->

電力整合性、信号整合性などをチェックして問題がない場合は、DRAM ストレージ ユニットに問題がある可能性を疑うしかありません。問題を解決するには、次の方法を試すことができます。

<!-- Source EN PDF p.58, block 568 -->

1\. pd_idleとsr_idleをオフにして動作確認します。

<!-- Source EN PDF p.58, block 569 -->

2\. DDR3 用の DRAM DLL をバイパスします。

<!-- Source EN PDF p.58, block 570 -->

3\。一部のメモリ セルの問題は、DDR テスト ツールで検出できます。 DDR テスト ツールは補助ツールとしてのみ使用されることに注意してください。テストツールに合格したからといって、DRAM やボードの安定性に問題がないことを意味するものではありません。

<!-- Source EN PDF p.59, block 571 -->

## 3. . 第3章 DDR検証プロセス {#3-chapter-3-ddr-verification-process}

<!-- Source EN PDF p.59, block 572 -->

NOTE

<!-- Source EN PDF p.59, block 573 -->

1\。 Linux 4.19、Linux 5.10、Linux 6.1 以降のバージョンのカーネル、Android OS については、「Android OS DDR 検証プロセス」セクションを参照してください。 Buildroot、Yocto、Debian OS などについては、「Linux OS DDR 検証プロセス」セクションを参照してください。

<!-- Source EN PDF p.59, block 574 -->

2\。 Linux 3.10 カーネル バージョンについては、「Linux 3.10 DDR 検証プロセス」セクションを参照してください。

<!-- Source EN PDF p.59, block 575 -->

3\. RV1108とRK3308のDDR検証プロセスは、他のプラットフォームとは異なる。 詳細は、このドキュメントの「RV1108 DDR検証プロセス」および「RK3308 DDR検証プロセス」セクションを参照してください。

<!-- Source EN PDF p.59, block 576 -->

4\。このドキュメントで説明されているテスト ファイルは、検証プロセスに必要です。これらはこの文書に付属しています。

<!-- Source EN PDF p.59, block 577 -->

### 3.1 Android OS DDR 検証プロセス {#31-android-os-ddr-verification-process}

<!-- Source EN PDF p.59, block 578 -->

#### 3.1.1 Android OS コンパイルテストファームウェア {#311-android-os-compile-test-firmware}

<!-- Source EN PDF p.59, block 579 -->

まず、DDR 周波数スケーリング機能を有効にする必要があります。テスト マシンのボード レベルの DTS ファイルを開き、 dfi ノードと dmc ノードを見つけて、 status = "okay" を設定します。

<!-- Source EN PDF p.59, block 580 -->

```text
&dfi {
    status = "okay";
};
&dmc {
    status = "okay";
    ...
};
```

<!-- Source EN PDF p.59, block 581 -->

ここでは、DDR周波数スケーリングファームウェアのコンパイルの簡単な導入です。 詳細については、「Rockchip_Developer_Guide_DDR_EN」の「DDR周波数スケーリング機能を有効にする/無効化する方法」セクションを参照してください。

<!-- Source EN PDF p.59, block 582 -->

#### 3.1.2 Android OSのセットアップテスト環境 {#312-android-os-set-up-test-environment}

<!-- Source EN PDF p.59, block 583 -->

##### 3.1.2.1 ファームウェアのダウンロード {#3121-firmware-download}

<!-- Source EN PDF p.59, block 584 -->

テストの前に、次の情報を知っておく必要があります。

<!-- Source EN PDF p.59, block 585 -->

1 円 32bit OS または 64bit OS の

<!-- Source EN PDF p.60, block 586 -->

2\。テスト マシンの合計 DDR 容量。 (512MB または 1GB または 2GB ...)

<!-- Source EN PDF p.60, block 587 -->

3\. . 固定周波数テストでは、DDRは最大周波数を実行する必要があります。(533MHzまたは1560MHzまたは2112MHz ...)

<!-- Source EN PDF p.60, block 588 -->

##### 3.1.2.2 環境の自動セットアップ {#3122-automatically-set-up-environment}

<!-- Source EN PDF p.60, block 589 -->

1\. DDRテストファイルの「android_ddr_test_files」ディレクトリを入力し、push_files.batファイルをダブルクリックし、スクリプトのヒントとファームウェアタイプに応じて1または2を選択および入力します。 その後、テスト環境が自動的に完了するのを待っています。

<!-- Source EN PDF p.60, block 590 -->

注: スクリプトを実行した後、すべてが正常に実行されたかどうかを確認し、出力されたログでエラー メッセージがあるかどうかを確認する必要があります。

<!-- Source EN PDF p.60, block 591 -->

2\。自動セットアップに例外がない場合は、「テスト環境を手動でセットアップする」セクションをスキップできます。

<!-- Source EN PDF p.60, block 592 -->

##### 3.1.2.3 環境を手動でセットアップする {#3123-manually-set-up-environment}

<!-- Source EN PDF p.60, block 593 -->

自動的にテスト環境を設定できない場合は、手動で行うことができます。ディレクトリ「android_ddr_test_files」の次のファイルを選択してインストールしてください。

<!-- Source EN PDF p.60, block 594 -->

1\。フィッシングジョイをインストールします。

<!-- Source EN PDF p.60, block 595 -->

注: Fishingjoy はサードパーティの APK です。ご自身で入手してください。テスト期間中に自動的に実行できる他の A​​PK やビデオのループ再生を選択することもできます。

<!-- Source EN PDF p.60, block 596 -->

```text
<adb_tool> adb.exe install fishingjoy1.apk
```

<!-- Source EN PDF p.60, block 597 -->

2\。ストレスアプリテストをプッシュします。

<!-- Source EN PDF p.60, block 598 -->

linux 64bit または linux 32bit の test マシンのファームウェアによると、プッシュ用の "static_stressapptest" ディレクトリで、対応するバージョンの応力テストを選択します。

<!-- Source EN PDF p.60, block 599 -->

例:

<!-- Source EN PDF p.60, block 600 -->

ファームウェアがLinux 32bitの場合、stressapptest_32bitを選択してプッシュします。

<!-- Source EN PDF p.60, block 601 -->

```text
<adb_tool> adb.exe push stressapptest_32bit /data/stressapptest
<adb_tool> adb.exe shell chmod 0777 /data/stressapptest
```

<!-- Source EN PDF p.60, block 602 -->

ファームウェアがLinux 64bitの場合、stressapptest_64bitを選択してプッシュします。

<!-- Source EN PDF p.60, block 603 -->

```text
<adb_tool> adb.exe push stressapptest_64bit /data/stressapptest
<adb_tool> adb.exe shell chmod 0777 /data/stressapptest
```

<!-- Source EN PDF p.60, block 604 -->

3\。 memtester をプッシュします。

<!-- Source EN PDF p.60, block 605 -->

linux 64bit または linux 32bit の test マシンのファームウェアによると、プッシュ用の "static_memtester" ディレクトリにある memtester の対応するバージョンを選択します。

<!-- Source EN PDF p.61, block 606 -->

例:

<!-- Source EN PDF p.61, block 607 -->

ファームウェアがLinux 32bitの場合、memtester_32bitを選択してプッシュします。

<!-- Source EN PDF p.61, block 608 -->

```text
<adb_tool> adb.exe push memtester_32bit /data/memtester
<adb_tool> adb.exe shell chmod 0777 /data/memtester
```

<!-- Source EN PDF p.61, block 609 -->

ファームウェアがLinux 64bitの場合、memtester_64bitを選択してプッシュします。

<!-- Source EN PDF p.61, block 610 -->

```text
<adb_tool> adb.exe push memtester_64bit /data/memtester
<adb_tool> adb.exe shell chmod 0777 /data/memtester
```

<!-- Source EN PDF p.61, block 611 -->

4\。 ddr_freq_scan.sh を押します。

<!-- Source EN PDF p.61, block 612 -->

```text
<adb_tool> adb.exe push ddr_freq_scan.sh /data/ddr_freq_scan.sh
<adb_tool> adb.exe shell chmod 0777 /data/ddr_freq_scan.sh
```

<!-- Source EN PDF p.61, block 613 -->

5\。メモリ内のファイルシステム バッファ データをディスクに書き込みます。

<!-- Source EN PDF p.61, block 614 -->

```text
<adb_tool> adb.exe shell sync
```

<!-- Source EN PDF p.61, block 615 -->

##### 3.1.2.4 U ディスクとシリアル ポートを介したテスト環境のセットアップ {#3124-set-up-test-environment-through-u-disk-and-serial-port}

<!-- Source EN PDF p.61, block 616 -->

ADB に接続できない場合は、テストプロセスに必要なファイルを U ディスク経由でテストボードにコピーできます。そして、シリアル ポートを介してテスト環境を構築できます。

<!-- Source EN PDF p.61, block 617 -->

1\。準備作業。

<!-- Source EN PDF p.61, block 618 -->

マシンが電源を入れた後、機械がecho 1 > /sys/power/wake_lockでシステムに中断しないようにwake_lockを追加し、または設定->Dsiplay->Sleep->Neverスリープをすることでマシンを設定できます。

<!-- Source EN PDF p.61, block 619 -->

Uディスクはコンピュータに接続され、"android_ddr_test_files"をUディスクにコピーします。

<!-- Source EN PDF p.61, block 620 -->

root ユーザーに切り替えて権限を取得します。

<!-- Source EN PDF p.61, block 621 -->

```text
<rk3399:/ $> su
```

<!-- Source EN PDF p.61, block 622 -->

Uディスクはテストボードに接続され、 "android_ddr_test_files" 、 "static_memtester" および "static_stressapptest" ディレクトリの下のファイルをコピーします。 Uディスクは通常 /mnt/media_rw/\*\*\* ディレクトリにロードされます(\*\*:各Uディスクのノード名が異なる場合は、TABキーを使用して残りの部分を埋めてください)。

<!-- Source EN PDF p.61, block 623 -->

例:

<!-- Source EN PDF p.61, block 624 -->

USBドライブのマウントポイントが /mnt/media_rw/B4FE-5315 の場合、次のコマンドを実行します。

<!-- Source EN PDF p.61, block 625 -->

```text
<rk3399:/ #> cp -rf /mnt/media_rw/B4FE-5315/android_ddr_test_files /data/
<rk3399:/ #> cp -rf /mnt/media_rw/B4FE-5315/static_memtester /data/
<rk3399:/ #> cp -rf /mnt/media_rw/B4FE-5315/static_stressapptest /data/
```

<!-- Source EN PDF p.62, block 626 -->

2\。テスト環境を自動的にセットアップします。

<!-- Source EN PDF p.62, block 627 -->

テストマシンのファームウェアが Linux 32 ビットの場合は、対応する test_files_install_32bit.sh スクリプトを選択します。

<!-- Source EN PDF p.62, block 628 -->

```text
<rk3399:/ #> chmod 0777 /data/android_ddr_test_files/test_files_install_32bit.sh
<rk3399:/ #> /data/android_ddr_test_files/test_files_install_32bit.sh
```

<!-- Source EN PDF p.62, block 629 -->

テストマシンのファームウェアが Linux 64 ビットの場合は、対応する test_files_install_64bit.sh スクリプトを選択します。

<!-- Source EN PDF p.62, block 630 -->

```text
<rk3399:/ #> chmod 0777 /data/android_ddr_test_files/test_files_install_64bit.sh
<rk3399:/ #> /data/android_ddr_test_files/test_files_install_64bit.sh
```

<!-- Source EN PDF p.62, block 631 -->

出力されたログにより各項目が正常に実行されたかを確認する必要があります。自動セットアップに例外がない場合は、「テスト環境を手動でセットアップする」セクションをスキップできます。

<!-- Source EN PDF p.62, block 632 -->

3\。テスト環境を手動でセットアップします。

<!-- Source EN PDF p.62, block 633 -->

テスト環境のセットアップが自動的に失敗した場合は、手動でセットアップできます。

<!-- Source EN PDF p.62, block 634 -->

テストマシンのファームウェアが Linux 32bit の場合、テストに必要な対応ファイルをコピーします。

<!-- Source EN PDF p.62, block 635 -->

```text
<rk3399:/ #> cp /data/static_stressapptest/stressapptest_32bit /data/stressapptest
<rk3399:/ #> cp /data/static_memtester/memtester_32bit /data/memtester
<rk3399:/ #> cp /data/android_ddr_test_files/ddr_freq_scan.sh /data/ddr_freq_scan.sh
```

<!-- Source EN PDF p.62, block 636 -->

テストマシンのファームウェアが Linux 64bit の場合、テストに必要な対応ファイルをコピーします。

<!-- Source EN PDF p.62, block 637 -->

```text
<rk3399:/ #> cp /data/static_stressapptest/stressapptest_64bit /data/stressapptest
<rk3399:/ #> cp /data/static_memtester/memtester_64bit /data/memtester
<rk3399:/ #> cp /data/android_ddr_test_files/ddr_freq_scan.sh /data/ddr_freq_scan.sh
```

<!-- Source EN PDF p.62, block 638 -->

ファイルのアクセス許可を変更します。

<!-- Source EN PDF p.62, block 639 -->

```text
<rk3399:/ #> chmod 777 /data/memtester /data/stressapptest /data/ddr_freq_scan.sh
```

<!-- Source EN PDF p.62, block 640 -->

フィッシングジョイをインストールします。

<!-- Source EN PDF p.62, block 641 -->

注: Fishingjoy はサードパーティの APK です。ご自身で入手してください。テスト期間中に自動的に実行できる他の A​​PK やビデオのループ再生を選択することもできます。

<!-- Source EN PDF p.62, block 642 -->

```text
<rk3399:/ #> pm install /data/fishingjoy1.apk
```

<!-- Source EN PDF p.62, block 643 -->

メモリ内のファイルシステム バッファ データをディスクに書き込みます。

<!-- Source EN PDF p.62, block 644 -->

```text
<rk3399:/ #> sync
```

<!-- Source EN PDF p.63, block 645 -->

#### 3.1.3 Android OS の DDR 容量の検証 {#313-android-os-verify-ddr-capacity}

<!-- Source EN PDF p.63, block 646 -->

MemTotal 容量が `<rkxxxx:/ #>` 猫 /proc/meminfo によってテスト機械の実際の容量に一致しているかどうか点検して下さい。

<!-- Source EN PDF p.63, block 647 -->

ログ 例:

<!-- Source EN PDF p.63, block 648 -->

```text
rkxxxx:/ # cat /proc/meminfo
MemTotal: 2038904 kB
```

<!-- Source EN PDF p.63, block 649 -->

512MB は 533504kB にほぼ等しい

<!-- Source EN PDF p.63, block 650 -->

1GB は 1048576kB にほぼ等しい

<!-- Source EN PDF p.63, block 651 -->

1.5GB は 1582080kB にほぼ等しい

<!-- Source EN PDF p.63, block 652 -->

2GB は 2097152kB にほぼ等しい

<!-- Source EN PDF p.63, block 653 -->

3GB は 3145728kB にほぼ等しい

<!-- Source EN PDF p.63, block 654 -->

4GB は 4194304kB にほぼ等しい

<!-- Source EN PDF p.63, block 655 -->

システムのメモリ割り当て管理の違いにより、多少のずれは正常です。

<!-- Source EN PDF p.63, block 656 -->

#### 3.1.4 Android OS 修正 DDR 周波数テスト {#314-android-os-fix-ddr-frequency-test}

<!-- Source EN PDF p.63, block 657 -->

1\。フィッシングジョイを開きます。

<!-- Source EN PDF p.63, block 658 -->

2\。 root ユーザーに切り替えて権限を取得します。

<!-- Source EN PDF p.63, block 659 -->

```text
<rkxxxx:/ $> su
```

<!-- Source EN PDF p.63, block 660 -->

3\。 DDR周波数を修正します。

<!-- Source EN PDF p.63, block 661 -->

テストマシンがサポートする最大 DDR 周波数を設定してください。

<!-- Source EN PDF p.63, block 662 -->

例:

<!-- Source EN PDF p.63, block 663 -->

2112MHz を実行する必要がある場合。

<!-- Source EN PDF p.63, block 664 -->

```text
<rkxxxx:/ #> /data/ddr_freq_scan.sh 2112000000
```

<!-- Source EN PDF p.63, block 665 -->

1056MHz を実行する必要がある場合。

<!-- Source EN PDF p.63, block 666 -->

```text
<rkxxxx:/ #> /data/ddr_freq_scan.sh 1056000000
```

<!-- Source EN PDF p.63, block 667 -->

600MHz を実行する必要がある場合。

<!-- Source EN PDF p.63, block 668 -->

```text
<rkxxxx:/ #> /data/ddr_freq_scan.sh 600000000
```

<!-- Source EN PDF p.63, block 669 -->

4\。周波数が正しいことをログで確認します。

<!-- Source EN PDF p.64, block 670 -->

ログ 例:

<!-- Source EN PDF p.64, block 671 -->

```text
<rkxxxx:/ #> /data/ddr_freq_scan.sh 1560000000
already change to 1560000000 done.
change frequency to available max frequency done.
```

<!-- Source EN PDF p.64, block 672 -->

5\。 DDR テストに使用できる空きメモリ領域のサイズを取得します。

<!-- Source EN PDF p.64, block 673 -->

free -m コマンドを使用して、システム メモリの使用状況を確認します。一般に、新しいアプリケーションの起動に使用できるメモリ (つまり、「使用可能な」値) の 90% が DDR テストに使用されます。

<!-- Source EN PDF p.64, block 674 -->

ログ 例:

<!-- Source EN PDF p.64, block 675 -->

```text
<rkxxxx:/ #> free -m
               total used free shared buff/cache available
Mem: 3909 433 3294 9 181 3427
Swap: 0 0 0
```

<!-- Source EN PDF p.64, block 676 -->

新しいアプリケーションの起動に使用可能なメモリの現在の量 (つまり、「使用可能」値) が 3427MB の場合、DDR テスト用に選択されるメモリ空間のサイズは 3427MB \* 0.9 = 3084MB です。

> ソースの比較: 対応する中国語の段落では、3427MB が利用可能であると記載されていますが、3294MB*0.9=3084MB と計算されます。この英語のソースでは 3427MB*0.9 が使用されています。矛盾は黙って調整されるのではなく、記録されます。

<!-- Source EN PDF p.64, block 677 -->

6\。 StressApptest プログラムを実行します。テスト時間は 12 時間以上です。

<!-- Source EN PDF p.64, block 678 -->

StressApptest プログラムを実行する

<!-- Source EN PDF p.64, block 679 -->

StressApptest の主要なパラメータの説明:

<!-- Source EN PDF p.64, block 680 -->

-M mbytes: テスト用に割り当てるメモリ空間のサイズを MB 単位で指定します。

<!-- Source EN PDF p.64, block 681 -->

-s 秒: テストの継続時間を秒単位で指定します。 12 時間のテストの場合は、43200 秒を使用します。

<!-- Source EN PDF p.64, block 682 -->

例:

<!-- Source EN PDF p.64, block 683 -->

StressApptest に使用可能なメモリ容量が 3084MB で、テストを 12 時間 (43200 秒) 実行したい場合は、次のコマンドを実行します。

<!-- Source EN PDF p.64, block 684 -->

```text
<rkxxxx:/ #> /data/stressapptest -s 43200 -i 4 -C 4 -W --stop_on_errors -M 3084
```

<!-- Source EN PDF p.64, block 685 -->

テスト結果を確認する

<!-- Source EN PDF p.64, block 686 -->

テスト終了後、機械が正常に動作するか、fishjoyが正常に機能するか、stressapptestの結果がPASSまたはFAILであることをご確認ください。 tressapptest は 10 秒ごとにログを出力し、ログには残りのテスト時間が表示されます。完了後、結果が印刷されます。テストに合格すると、「ステータス: PASS - 修正されたエラーがないことを確認してください」と表示されます。テストが失敗した場合は、「ステータス: FAIL - テストでハードウェアの問題が検出されました」と出力されます。

<!-- Source EN PDF p.64, block 687 -->

7\。 memtester プログラムを実行すると、テスト時間は 12 時間以上になります。

<!-- Source EN PDF p.64, block 688 -->

memtesterプログラムを実行する

<!-- Source EN PDF p.64, block 689 -->

memtester の主要なパラメータの説明:

<!-- Source EN PDF p.64, block 690 -->

`<mem>`m:MBでテストのために割り当てるメモリ容量のサイズを指定します。

<!-- Source EN PDF p.64, block 691 -->

例:

<!-- Source EN PDF p.65, block 692 -->

memtester の使用可能なメモリ容量が 3084MB の場合、次のコマンドを実行します。

<!-- Source EN PDF p.65, block 693 -->

```text
<rkxxxx:/ #> /data/memtester 3084m
```

<!-- Source EN PDF p.65, block 694 -->

テスト結果を確認します。

<!-- Source EN PDF p.65, block 695 -->

テストの最後に、マシンが正常に動作するか、fishjoy が正常に機能するか、memtester がエラーを報告するかどうかを確認してください。 DDR テスト ファイル内の memtester が変更されており、エラーが見つかった場合は自動的に停止されます。 memtester が 12 時間以上実行されている場合は、テスト プロセスでエラーが見つからなかったことを示します。

<!-- Source EN PDF p.65, block 696 -->

memtester はエラーを検出しなかった場合、次のログを出力し続けます。

<!-- Source EN PDF p.65, block 697 -->

```text
Loop 10:
    Stuck Address : ok
    Random Value : ok
    Compare XOR : ok
    Compare SUB : ok
    Compare MUL : ok
    Compare DIV : ok
    Compare OR : ok
    Compare AND : ok
    Sequential Increment: ok
    Solid Bits : ok
    Block Sequential : ok
    Checkerboard : ok
    Bit Spread : ok
    Bit Flip : ok
    Walking Ones : ok
    Walking Zeroes : ok
```

<!-- Source EN PDF p.65, block 698 -->

memtester でエラーが見つかった場合、テストは自動的に停止して終了します。ログは次のように出力されます。

<!-- Source EN PDF p.65, block 699 -->

```text
FAILURE: 0xffffffff != 0xffffbfff at offset 0x03b7d9e4.
EXIT_FAIL_OTHERTEST
```

<!-- Source EN PDF p.65, block 700 -->

#### 3.1.5 Android OS DDR 周波数スケーリング {#315-android-os-ddr-frequency-scaling}

<!-- Source EN PDF p.65, block 701 -->

1\。フィッシングジョイを開きます。

<!-- Source EN PDF p.65, block 702 -->

2\。 root ユーザーに切り替えて権限を取得します。

<!-- Source EN PDF p.65, block 703 -->

```text
<rkxxxx:/$> su
```

<!-- Source EN PDF p.65, block 704 -->

3\。バックステージで memtester を実行します。

<!-- Source EN PDF p.65, block 705 -->

memtester の主要なパラメータの説明:

<!-- Source EN PDF p.65, block 706 -->

`<mem>`m:MBでテストのために割り当てるメモリ容量のサイズを指定します。

<!-- Source EN PDF p.66, block 707 -->

例:

<!-- Source EN PDF p.66, block 708 -->

DDR テストに使用できるメモリ空間のサイズを取得する方法については、前のセクション「DDR 周波数テストの修正」の関連手順を参照してください。

<!-- Source EN PDF p.66, block 709 -->

memtester の使用可能なメモリ容量が 3084MB の場合、次のコマンドを実行します。

<!-- Source EN PDF p.66, block 710 -->

```text
<rkxxxx:/ #> /data/memtester 3084m
```

<!-- Source EN PDF p.66, block 711 -->

4\。テスト スクリプトを実行します。

<!-- Source EN PDF p.66, block 712 -->

```text
<rkxxxx9:/ #> /data/ddr_freq_scan.sh
```

<!-- Source EN PDF p.66, block 713 -->

注: 可変周波数テスト中は、周波数が強制的に変更されるため、帯域幅の不足などの理由により、マシンに画面のちらつきなどの現象が発生することがありますが、これは通常の現象です。

<!-- Source EN PDF p.66, block 714 -->

5\。テスト結果を確認します。テスト時間は 12 時間以上です。

<!-- Source EN PDF p.66, block 715 -->

フィッシングジョイが正常に動作するか、機械が正常に動作するかを確認します。

<!-- Source EN PDF p.66, block 716 -->

周波数スケーリングプログラムが正常に動作しているか、周波数スケーリングログが正常に出力されているかを確認します。

<!-- Source EN PDF p.66, block 717 -->

ログ 例:

<!-- Source EN PDF p.66, block 718 -->

```text
DDR freq will change to 600000000 8786
already change to 600000000 done
DDR freq will change to 800000000 8787
already change to 800000000 done
DDR freq will change to 200000000 8788
already change to 200000000 done
```

<!-- Source EN PDF p.66, block 719 -->

memtesterが正常に動作するか確認します。

<!-- Source EN PDF p.66, block 720 -->

`<rkxxxx:/ #>` ps\|memtesterがまだ実行中かどうかを確認する grep memtesterコマンド。

<!-- Source EN PDF p.66, block 721 -->

例:

<!-- Source EN PDF p.66, block 722 -->

```text
<rkxxxx:/ #> ps | grep memtester
root 14309 1730 74332 68156 0 5e980bf564 R /data/memtester
```

<!-- Source EN PDF p.66, block 723 -->

#### 3.1.6 Android OSの再起動テスト {#316-android-os-reboot-test}

<!-- Source EN PDF p.66, block 724 -->

電卓による再起動テスト

<!-- Source EN PDF p.66, block 725 -->

== マシンがスリープ状態にならないようにするには、設定 -> セキュリティ -> 画面ロックの設定 -> なしの順に選択して、マシンがロック画面インターフェイスをスキップし、メイン インターフェイスに直接入るようにします。同時に、設定->ディスプレイ->スリープ->スリープしないでマシンを設定し、起きたままにします。==

<!-- Source EN PDF p.66, block 726 -->

電卓を開き、「83991906=」と入力し、「RebootTest」をクリックします。試験時間は 12 時間以上である必要があります。

<!-- Source EN PDF p.67, block 727 -->

#### 3.1.7 Android OSのスリープテスト {#317-android-os-sleep-test}

<!-- Source EN PDF p.67, block 728 -->

RK3399 LPDDR4では、このテストが必要です。 このテストは他のDDRタイプやその他のプラットフォームでオプションです。

<!-- Source EN PDF p.67, block 729 -->

電卓による睡眠テスト

<!-- Source EN PDF p.67, block 730 -->

ADBに接続しているUSBケーブルを抜きます。電卓を開き、「83991906=」と入力し、「SleepTest」をクリックします。試験時間は12時間以上となります。

<!-- Source EN PDF p.67, block 731 -->

### 3.2 Linux OS DDR 検証プロセス {#32-linux-os-ddr-verification-process}

<!-- Source EN PDF p.67, block 732 -->

#### 3.2.1 Linux OS コンパイルテストファームウェア {#321-linux-os-compile-test-firmware}

<!-- Source EN PDF p.67, block 733 -->

まず、DDR 周波数スケーリング機能を有効にする必要があります。テスト マシンのボード レベルの DTS ファイルを開き、 dfi ノードと dmc ノードを見つけて、 status = "okay" を設定します。

<!-- Source EN PDF p.67, block 734 -->

```text
&dfi {
    status = "okay";
};
&dmc {
    status = "okay";
    ...
};
```

<!-- Source EN PDF p.67, block 735 -->

ここでは、DDR周波数スケーリングファームウェアのコンパイルの簡単な導入です。 詳細については、「Rockchip_Developer_Guide_DDR_EN」の「DDR周波数スケーリング機能を有効にする/無効化する方法」セクションを参照してください。

<!-- Source EN PDF p.67, block 736 -->

#### 3.2.2 Linux OSセットアップテスト環境 {#322-linux-os-set-up-test-environment}

<!-- Source EN PDF p.67, block 737 -->

##### 3.2.2.1 ファームウェアのダウンロード {#3221-firmware-download}

<!-- Source EN PDF p.67, block 738 -->

テストの前に、次の情報を知っておく必要があります。

<!-- Source EN PDF p.67, block 739 -->

1 円 32bit OS または 64bit OS の

<!-- Source EN PDF p.67, block 740 -->

2\。テスト マシンの合計 DDR 容量。 (512MB または 1GB または 2GB ...)

<!-- Source EN PDF p.67, block 741 -->

3\. . 固定周波数テストでは、DDRは最大周波数を実行する必要があります。(533MHzまたは1560MHzまたは2112MHz ...)

<!-- Source EN PDF p.67, block 742 -->

##### 3.2.2.2 環境のセットアップ {#3222-set-up-environment}

<!-- Source EN PDF p.67, block 743 -->

SDK ファームウェアには、/rockchip-test ディレクトリにある「ROCKCHIPS TEST TOOLS」が付属しています。

<!-- Source EN PDF p.68, block 744 -->

ファームウェアに「ROCKCHIPS TEST TOOLS」が含まれていない (つまり、/rockchip-test ディレクトリが欠落している) サードパーティ製の OS の場合は、DDR テスト リソース ファイルから次のファイルをマシンに手動でコピーしてください。一部のスクリプトでは、技術担当者による移植と適応が必要になる場合があります。

<!-- Source EN PDF p.68, block 745 -->

```text
1. linux_ddr_test_files/ddr_freq_scaling.sh
```

<!-- Source EN PDF p.68, block 746 -->

```text
2. linux_ddr_test_files/test_stress_glmark2.sh
```

<!-- Source EN PDF p.68, block 747 -->

```text
3. linux_ddr_test_files/auto_reboot.sh
```

<!-- Source EN PDF p.68, block 748 -->

```text
4. linux_ddr_test_files/suspend_resume.sh
```

<!-- Source EN PDF p.68, block 749 -->

5\。 テストマシンのファームウェアがLinux 64ビットである場合は、static_stressapptest / stressapptest_64bit、static_stressapptest / memtester_64bitを選択します。 ファームウェアがLinux 32ビットの場合、static_stressapptest / stressapptest_32bit、static_stressapptest / memtester_32bitを選択します。

<!-- Source EN PDF p.68, block 750 -->

#### 3.2.3 Linux OS の DDR 容量の検証 {#323-linux-os-verify-ddr-capacity}

<!-- Source EN PDF p.68, block 751 -->

root@rkxxxx:/# cat /proc/meminfo により、MemTotal 容量がテスト マシンの実際の容量と一致するかどうかを確認します。

<!-- Source EN PDF p.68, block 752 -->

ログ 例:

<!-- Source EN PDF p.68, block 753 -->

```text
root@rkxxxx:/# cat /proc/meminfo
MemTotal: 2038904 kB
```

<!-- Source EN PDF p.68, block 754 -->

512MB は 533504kB にほぼ等しい

<!-- Source EN PDF p.68, block 755 -->

1GB は 1048576kB にほぼ等しい

<!-- Source EN PDF p.68, block 756 -->

1.5GB は 1582080kB にほぼ等しい

<!-- Source EN PDF p.68, block 757 -->

2GB は 2097152kB にほぼ等しい

<!-- Source EN PDF p.68, block 758 -->

3GB は 3145728kB にほぼ等しい

<!-- Source EN PDF p.68, block 759 -->

4GB は 4194304kB にほぼ等しい

<!-- Source EN PDF p.68, block 760 -->

システムのメモリ割り当て管理の違いにより、多少のずれは正常です。

<!-- Source EN PDF p.68, block 761 -->

#### 3.2.4 Linux OS 修正 DDR 周波数テスト {#324-linux-os-fix-ddr-frequency-test}

<!-- Source EN PDF p.68, block 762 -->

1\。 glmark2、または GPU または NPU を使用し、継続的に実行できる別のアプリケーションを開きます。

<!-- Source EN PDF p.68, block 763 -->

```text
root@rkxxxx:/# /rockchip-test/gpu/test_stress_glmark2.sh > /dev/null &
```

<!-- Source EN PDF p.68, block 764 -->

2\。 DDR周波数を修正します。

<!-- Source EN PDF p.68, block 765 -->

テストマシンがサポートする最大 DDR 周波数を設定してください。

<!-- Source EN PDF p.68, block 766 -->

例:

<!-- Source EN PDF p.68, block 767 -->

1332MHz を実行する必要がある場合。

<!-- Source EN PDF p.69, block 768 -->

```text
root@rkxxxx:/# /rockchip-test/ddr/ddr_freq_scaling.sh 1332000000
```

<!-- Source EN PDF p.69, block 769 -->

1056MHz を実行する必要がある場合。

<!-- Source EN PDF p.69, block 770 -->

```text
root@rkxxxx:/# /rockchip-test/ddr/ddr_freq_scaling.sh 1056000000
```

<!-- Source EN PDF p.69, block 771 -->

3\。周波数が正しいことを確認してください。

<!-- Source EN PDF p.69, block 772 -->

ログ 例:

<!-- Source EN PDF p.69, block 773 -->

```text
root@rkxxxx:/# cat /sys/class/devfreq/dmc/cur_freq
1332000000
```

<!-- Source EN PDF p.69, block 774 -->

4\。 DDR テストに使用できる空きメモリ領域のサイズを取得します。

<!-- Source EN PDF p.69, block 775 -->

free -m コマンドを使用して、システム メモリの使用状況を確認します。一般に、新しいアプリケーションの起動に使用できるメモリ (つまり、「使用可能な」値) の 90% が DDR テストに使用されます。

<!-- Source EN PDF p.69, block 776 -->

ログ 例:

<!-- Source EN PDF p.69, block 777 -->

```text
root@rkxxxx:/# free -m
               total used free shared buff/cache available
Mem: 3909 433 3294 9 181 3427
Swap: 0 0 0
```

<!-- Source EN PDF p.69, block 778 -->

新しいアプリケーションの起動に使用可能なメモリの現在の量 (つまり、「使用可能」値) が 3427MB の場合、DDR テスト用に選択されるメモリ空間のサイズは 3427MB \* 0.9 = 3084MB です。

> ソースの比較: 対応する中国語の段落では、3427MB が利用可能であると記載されていますが、3294MB*0.9=3084MB と計算されます。この英語のソースでは 3427MB*0.9 が使用されています。矛盾は黙って調整されるのではなく、記録されます。

<!-- Source EN PDF p.69, block 779 -->

5\。 StressApptest プログラムを実行します。テスト時間は 12 時間以上です。

<!-- Source EN PDF p.69, block 780 -->

StressApptest プログラムを実行する

<!-- Source EN PDF p.69, block 781 -->

StressApptest の主要なパラメータの説明:

<!-- Source EN PDF p.69, block 782 -->

-M mbytes: テスト用に割り当てるメモリ空間のサイズを MB 単位で指定します。

<!-- Source EN PDF p.69, block 783 -->

-s 秒: テストの継続時間を秒単位で指定します。 12 時間のテストの場合は、43200 秒を使用します。

<!-- Source EN PDF p.69, block 784 -->

例:

<!-- Source EN PDF p.69, block 785 -->

StressApptest に使用可能なメモリ容量が 3084MB で、テストを 12 時間 (43200 秒) 実行したい場合は、次のコマンドを実行します。

<!-- Source EN PDF p.69, block 786 -->

```text
root@rkxxxx:/# stressapptest -s 43200 -i 4 -C 4 -W --stop_on_errors -M 3084
```

<!-- Source EN PDF p.69, block 787 -->

テスト結果を確認する

<!-- Source EN PDF p.69, block 788 -->

テストの最後に、マシンが正常に動作するか、glmark2 が正常に機能するか、stressapptest の結果が PASS または FAIL であることを確認してください。 tressapptest は 10 秒ごとにログを出力し、ログには残りのテスト時間が表示されます。完了後、結果が印刷されます。テストに合格すると、「ステータス: PASS - 修正されたエラーがないことを確認してください」と出力されます。テストが失敗した場合は、「ステータス: FAIL - テストでハードウェアの問題が検出されました」と表示されます。

<!-- Source EN PDF p.70, block 789 -->

6\。 memtester プログラムを実行すると、テスト時間は 12 時間以上になります。

<!-- Source EN PDF p.70, block 790 -->

memtesterプログラムを実行する

<!-- Source EN PDF p.70, block 791 -->

memtester の主要なパラメータの説明:

<!-- Source EN PDF p.70, block 792 -->

`<mem>`m:MBでテストのために割り当てるメモリ容量のサイズを指定します。

<!-- Source EN PDF p.70, block 793 -->

例:

<!-- Source EN PDF p.70, block 794 -->

memtester の使用可能なメモリ容量が 3084MB の場合、次のコマンドを実行します。

<!-- Source EN PDF p.70, block 795 -->

```text
root@rkxxxx:/# memtester 3084m
```

<!-- Source EN PDF p.70, block 796 -->

テスト結果を確認します。

<!-- Source EN PDF p.70, block 797 -->

テストの最後に、マシンが正常に動作するか、glmark2 が正常に機能するか、memtester がエラーを報告するかどうかを確認してください。 DDR テスト ファイルの memtester が変更されており、エラーが見つかった場合は自動的に停止されます。 memtester が 12 時間以上実行されている場合は、テスト プロセスでエラーが見つからなかったことを示します。

<!-- Source EN PDF p.70, block 798 -->

memtester はエラーを検出しなかった場合、次のログを出力し続けます。

<!-- Source EN PDF p.70, block 799 -->

```text
Loop 10:
    Stuck Address : ok
    Random Value : ok
    Compare XOR : ok
    Compare SUB : ok
    Compare MUL : ok
    Compare DIV : ok
    Compare OR : ok
    Compare AND : ok
    Sequential Increment: ok
    Solid Bits : ok
    Block Sequential : ok
    Checkerboard : ok
    Bit Spread : ok
    Bit Flip : ok
    Walking Ones : ok
    Walking Zeroes : ok
```

<!-- Source EN PDF p.70, block 800 -->

memtester でエラーが見つかった場合、テストは自動的に停止して終了します。ログは次のように出力されます。

<!-- Source EN PDF p.70, block 801 -->

```text
FAILURE: 0xffffffff != 0xffffbfff at offset 0x03b7d9e4.
EXIT_FAIL_OTHERTEST
```

<!-- Source EN PDF p.71, block 802 -->

#### 3.2.5 Linux OS の DDR 周波数スケーリング {#325-linux-os-ddr-frequency-scaling}

<!-- Source EN PDF p.71, block 803 -->

1\。 glmark2、または GPU または NPU を使用し、継続的に実行できる別のアプリケーションを開きます。

<!-- Source EN PDF p.71, block 804 -->

```text
root@rkxxxx:/# /rockchip-test/gpu/test_stress_glmark2.sh > /dev/null &
```

<!-- Source EN PDF p.71, block 805 -->

2\。バックステージで memtester を実行します。

<!-- Source EN PDF p.71, block 806 -->

memtester の主要なパラメータの説明:

<!-- Source EN PDF p.71, block 807 -->

`<mem>`m:MBでテストのために割り当てるメモリ容量のサイズを指定します。

<!-- Source EN PDF p.71, block 808 -->

例:

<!-- Source EN PDF p.71, block 809 -->

DDR テストに使用できるメモリ空間のサイズを取得する方法については、前のセクション「DDR 周波数テストの修正」の関連手順を参照してください。

<!-- Source EN PDF p.71, block 810 -->

memtester の使用可能なメモリ容量が 3084MB の場合、次のコマンドを実行します。

<!-- Source EN PDF p.71, block 811 -->

```text
root@rkxxxx:/# memtester 3084m > /data/memtester_log.txt &
```

<!-- Source EN PDF p.71, block 812 -->

3\。テスト スクリプトを実行します。

<!-- Source EN PDF p.71, block 813 -->

```text
root@rkxxxx:/# /rockchip-test/ddr/ddr_freq_scaling.sh
```

<!-- Source EN PDF p.71, block 814 -->

注: 可変周波数テスト中は、周波数が強制的に変更されるため、帯域幅の不足などの理由により、マシンに画面のちらつきなどの現象が発生することがありますが、これは通常の現象です。

<!-- Source EN PDF p.71, block 815 -->

4\。テスト結果を確認します。テスト時間は 12 時間以上です。

<!-- Source EN PDF p.71, block 816 -->

glmark2が正常に動作するか、マシンが正常に動作するかを確認します。

<!-- Source EN PDF p.71, block 817 -->

周波数スケーリングプログラムが正常に動作しているか、周波数スケーリングログが正常に出力されているかを確認します。

<!-- Source EN PDF p.71, block 818 -->

ログ 例:

<!-- Source EN PDF p.71, block 819 -->

```text
cnt: 2315, ddr freq: success change to 528000000 Hz
cnt: 2316, ddr freq: success change to 528000000 Hz
cnt: 2317, ddr freq: success change to 1332000000 Hz
```

<!-- Source EN PDF p.71, block 820 -->

memtesterが正常に動作するか確認します。

<!-- Source EN PDF p.71, block 821 -->

root@rkxxxx:/# ps \| を送信中grep memtester コマンドを使用して、memtester がまだ実行中かどうかを確認します。

<!-- Source EN PDF p.71, block 822 -->

例:

<!-- Source EN PDF p.71, block 823 -->

```text
root@rkxxxx:/# ps | grep memtester
root 14309 1730 74332 68156 0 5e980bf564 R /data/memtester
```

<!-- Source EN PDF p.72, block 824 -->

#### 3.2.6 Linux OSの再起動テスト {#326-linux-os-reboot-test}

<!-- Source EN PDF p.72, block 825 -->

1\。テスト スクリプトを実行します。

<!-- Source EN PDF p.72, block 826 -->

```text
root@rkxxxx:/# /rockchip-test/auto_reboot/auto_reboot.sh
```

<!-- Source EN PDF p.72, block 827 -->

2\。テストを 12 時間以上実行し、デバイスが適切に機能しているかどうかを確認します。次のコマンドを使用してテストを停止できます。

<!-- Source EN PDF p.72, block 828 -->

```text
root@rkxxxx:/# echo off > /userdata/rockchip-test/reboot_cnt
```

<!-- Source EN PDF p.72, block 829 -->

#### 3.2.7 Linux OS スリープ テスト {#327-linux-os-sleep-test}

<!-- Source EN PDF p.72, block 830 -->

1\。テスト スクリプトを実行します。

<!-- Source EN PDF p.72, block 831 -->

```text
root@rkxxxx:/# /rockchip-test/suspend_resume/suspend_resume.sh
```

<!-- Source EN PDF p.72, block 832 -->

2\。テストを 12 時間以上実行し、デバイスが適切に機能しているかどうかを確認します。

<!-- Source EN PDF p.72, block 833 -->

### 3.3 Linux 3.10 DDR 検証プロセス {#33-linux-310-ddr-verification-process}

<!-- Source EN PDF p.72, block 834 -->

#### 3.3.1 Linux 3.10 コンパイル テスト ファームウェア {#331-linux-310-compile-test-firmware}

<!-- Source EN PDF p.72, block 835 -->

カーネルコードのメニュー設定を構成し、システムタイプを入力し、DDRテストとpm_testsを選択します。

<!-- Source EN PDF p.72, block 836 -->

```text
menuconfig
System Type --->
  [*] /sys/pm_tests/ support
  [*] DDR Test
```

<!-- Source EN PDF p.72, block 837 -->

menuconfig に [] /sys/pm_tests/ support オプションがない場合は、「Rockchip_Developer_Guide_DDR_EN」の「DDR 周波数を修正する方法」および「カーネルで DDR 周波数スケーリング機能を有効/無効にする方法」のセクションを参照して、固定またはスケーリングされた DDR 周波数ファームウェアをコンパイルしてください。

<!-- Source EN PDF p.72, block 838 -->

#### 3.3.2 Linux 3.10 テスト環境のセットアップ {#332-linux-310-set-up-test-environment}

<!-- Source EN PDF p.72, block 839 -->

##### 3.3.2.1 ファームウェアのダウンロード {#3321-download-firmware}

<!-- Source EN PDF p.72, block 840 -->

テストの前に、次の情報を知っておく必要があります。

<!-- Source EN PDF p.72, block 841 -->

1\。 Androidのバージョン情報のテストファームウェア。 (例: android4.4、android5.0、android6.0、android7.1 ...)

<!-- Source EN PDF p.73, block 842 -->

. . 32bit OS または 64bit OS の

<!-- Source EN PDF p.73, block 843 -->

3\。マシンの合計 DDR 容量。 (例: 512MB または 1GB または 2GB ...)

<!-- Source EN PDF p.73, block 844 -->

4\。固定周波数テストの場合、DDR の最大周波数で実行する必要があります。 (例: 456MHz または 533MHz ...)

<!-- Source EN PDF p.73, block 845 -->

5\。スケーリングされた周波数テストでは、DDR の周波数範囲を実行する必要があります。 (例: 200MHz - 456MHz または 200MHz - 533MHz ...)

<!-- Source EN PDF p.73, block 846 -->

##### 3.3.2.2 テスト環境の自動セットアップ {#3322-automatically-set-up-test-environment}

<!-- Source EN PDF p.73, block 847 -->

DDRテストファイルの「linux3.10_ddr_test_files」ディレクトリを入力し、push_files.batを直接ダブルクリックし、スクリプトのヒントやファームウェアタイプに応じて1つまたは2つを選択および入力します。 その後、テスト環境が自動的に完了するまで待ちます。 エラーが報告されていない場合は、「手動テスト環境を設定」セクションをスキップできます。

<!-- Source EN PDF p.73, block 848 -->

##### 3.3.2.3 テスト環境を手動でセットアップする {#3323-manually-set-up-test-environment}

<!-- Source EN PDF p.73, block 849 -->

テスト環境のセットアップが自動的に失敗した場合は、手動でセットアップできます。 「linux3.10_ddr_test_files」ディレクトリにある以下のファイルを選択してインストールしてください。

<!-- Source EN PDF p.73, block 850 -->

1\。フィッシングジョイをインストールします。

<!-- Source EN PDF p.73, block 851 -->

```text
<adb_tool> adb.exe install fishingjoy1.apk
```

<!-- Source EN PDF p.73, block 852 -->

2\。 Google StressApptest をプッシュします。

<!-- Source EN PDF p.73, block 853 -->

ファームウェアのバージョンに応じて、対応するバージョンのtressapptestをプッシュしてください。

<!-- Source EN PDF p.73, block 854 -->

```text
<adb_tool> adb.exe root
<adb_tool> adb.exe remount
<adb_tool> adb.exe push libstlport.so /system/lib/libstlport.so
<adb_tool> adb.exe shell chmod 644 /system/lib/libstlport.so
```

<!-- Source EN PDF p.73, block 855 -->

ファームウェアバージョンが android4.4 の場合、stressapptest_android4.4 を選択して、プッシュしてください。

<!-- Source EN PDF p.73, block 856 -->

```text
<adb_tool> adb.exe push stressapptest_android4.4 /data/stressapptest
<adb_tool> adb.exe shell chmod 0777 /data/stressapptest
```

<!-- Source EN PDF p.73, block 857 -->

ファームウェアのバージョンがandroid4.4でない場合は、stressapptestを選択してプッシュしてください。

<!-- Source EN PDF p.73, block 858 -->

```text
<adb_tool> adb.exe push stressapptest /data/stressapptest
<adb_tool> adb.exe shell chmod 0777 /data/stressapptest
```

<!-- Source EN PDF p.73, block 859 -->

3\。 memtester をプッシュします。

<!-- Source EN PDF p.73, block 860 -->

ファームウェアのバージョンに応じて、対応する memtester をプッシュしてください。

<!-- Source EN PDF p.73, block 861 -->

例:

<!-- Source EN PDF p.73, block 862 -->

試験機械のファームウェアがLinux 32bitの場合、memtester_32bitを選択して押します。

<!-- Source EN PDF p.74, block 863 -->

```text
<adb_tool> adb.exe push memtester_32bit /data/memtester
<adb_tool> adb.exe shell chmod 644 /data/memtester
```

<!-- Source EN PDF p.74, block 864 -->

試験機械のファームウェアがLinux 64bitの場合、memtester_64bitを選択して押します。

<!-- Source EN PDF p.74, block 865 -->

```text
<adb_tool> adb.exe push memtester_64bit /data/memtester
<adb_tool> adb.exe shell chmod 644 /data/memtester
```

<!-- Source EN PDF p.74, block 866 -->

4 円 同期

<!-- Source EN PDF p.74, block 867 -->

```text
<adb_tool> adb.exe shell sync
```

<!-- Source EN PDF p.74, block 868 -->

#### 3.3.3 Linux 3.10 DDR 容量の確認 {#333-linux-310-verify-ddr-capacity}

<!-- Source EN PDF p.74, block 869 -->

MemTotal 容量が `<rkxxxx:/ $>` 猫 /proc/meminfo によってテスト機械の実際の容量に一致しているかどうか点検して下さい

<!-- Source EN PDF p.74, block 870 -->

ログ 例:

<!-- Source EN PDF p.74, block 871 -->

```text
<rkxxxx:/ $> cat /proc/meminfo
MemTotal: 2038904 kB
```

<!-- Source EN PDF p.74, block 872 -->

512MB は 533504kB にほぼ等しい

<!-- Source EN PDF p.74, block 873 -->

1GB は 1048576kB にほぼ等しい

<!-- Source EN PDF p.74, block 874 -->

1.5GB は 1582080kB にほぼ等しい

<!-- Source EN PDF p.74, block 875 -->

2GB は 2097152kB にほぼ等しい

<!-- Source EN PDF p.74, block 876 -->

3GB は 3145728kB にほぼ等しい

<!-- Source EN PDF p.74, block 877 -->

4GB は 4194304kB にほぼ等しい

<!-- Source EN PDF p.74, block 878 -->

システムのメモリ割り当て管理の違いにより、多少のずれは正常です。

<!-- Source EN PDF p.74, block 879 -->

#### 3.3.4 Linux 3.10 修正 DDR 周波数テスト {#334-linux-310-fix-ddr-frequency-test}

<!-- Source EN PDF p.74, block 880 -->

1\。フィッシングジョイを開きます。

<!-- Source EN PDF p.74, block 881 -->

2\。シリアルコンソールからsuコマンドを送信します。

<!-- Source EN PDF p.74, block 882 -->

```text
<rkxxxx:/ $> su
```

<!-- Source EN PDF p.74, block 883 -->

3\。 DDR周波数を修正します。

<!-- Source EN PDF p.74, block 884 -->

テストマシンがサポートする最大 DDR 周波数を設定してください。

<!-- Source EN PDF p.74, block 885 -->

例:

<!-- Source EN PDF p.74, block 886 -->

最大 DDR 周波数が 533MHz の場合。

<!-- Source EN PDF p.75, block 887 -->

```text
<rkxxxx:/ #> echo set clk_ddr 533000000 > /sys/pm_tests/clk_rate
```

<!-- Source EN PDF p.75, block 888 -->

4\。 Google StressApptest テストを行ってください。テスト時間は 12 時間以上です。

<!-- Source EN PDF p.75, block 889 -->

合計容量が 512MB の場合、stressapptest に 64MB を適用します。

<!-- Source EN PDF p.75, block 890 -->

```text
<rkxxxx:/ #> /data/stressapptest -s 43200 -i 4 -C 4 -W --stop_on_errors -M 64
```

<!-- Source EN PDF p.75, block 891 -->

合計容量が 1GB の場合、stressapptest に 128MB を適用します。

<!-- Source EN PDF p.75, block 892 -->

```text
<rkxxxx:/ #> /data/stressapptest -s 43200 -i 4 -C 4 -W --stop_on_errors -M 128
```

<!-- Source EN PDF p.75, block 893 -->

合計容量が 2GB の場合、stressapptest に 256MB を適用します。

<!-- Source EN PDF p.75, block 894 -->

```text
<rkxxxx:/ #> /data/stressapptest -s 43200 -i 4 -C 4 -W --stop_on_errors -M 256
```

<!-- Source EN PDF p.75, block 895 -->

合計容量が 4MB の場合、stressapptest に 512MB を適用します。

<!-- Source EN PDF p.75, block 896 -->

```text
<rkxxxx:/ #> /data/stressapptest -s 43200 -i 4 -C 4 -W --stop_on_errors -M 512
```

<!-- Source EN PDF p.75, block 897 -->

5\。テスト結果を確認します。

<!-- Source EN PDF p.75, block 898 -->

テスト終了後、機械が正常に動作するか、fishjoyが正常に機能するか、stressapptestの結果がPASSまたはFAILであることをご確認ください。 tressapptest は 10 秒ごとにログを出力し、ログには残りのテスト時間が表示されます。完了後、結果が印刷されます。合格した場合、ステータス: PASS が表示されます。失敗した場合は、ステータス: FAIL が出力されます。

<!-- Source EN PDF p.75, block 899 -->

6\。 memtester テストを行うと、テスト時間は 12 時間以上になります。

<!-- Source EN PDF p.75, block 900 -->

合計容量が512MBの場合、memtesterに64MBを適用します。

<!-- Source EN PDF p.75, block 901 -->

```text
<rkxxxx:/ #> /data/memtester 64m
```

<!-- Source EN PDF p.75, block 902 -->

合計容量が1GBの場合、memtesterに128MBを適用します。

<!-- Source EN PDF p.75, block 903 -->

```text
<rkxxxx:/ #> /data/memtester 128m
```

<!-- Source EN PDF p.75, block 904 -->

合計容量が2GBの場合、memtesterに256MBを適用します。

<!-- Source EN PDF p.75, block 905 -->

```text
<rkxxxx:/ #> /data/memtester 256m
```

<!-- Source EN PDF p.75, block 906 -->

合計容量が4GBの場合、memtesterに512MBを適用します。

<!-- Source EN PDF p.75, block 907 -->

```text
<rkxxxx:/ #> /data/memtester 512m
```

<!-- Source EN PDF p.75, block 908 -->

7\。テスト結果を確認します。

<!-- Source EN PDF p.76, block 909 -->

テストの最後に、マシンが正常に動作するか、fishjoy が正常に機能するか、memtester がエラーを報告するかどうかを確認してください。 DDR テスト ファイル内の memtester が変更されており、テスト プロセスでエラーが見つかった場合は自動的に停止されます。 memtester が 12 時間以上実行されている場合は、テスト プロセスでエラーが見つからなかったことを示します。

<!-- Source EN PDF p.76, block 910 -->

memtester はエラーを検出しなかった場合、次のログを出力し続けます。

<!-- Source EN PDF p.76, block 911 -->

```text
Loop 10:
    Stuck Address : ok
    Random Value : ok
    Compare XOR : ok
    Compare SUB : ok
    Compare MUL : ok
    Compare DIV : ok
    Compare OR : ok
    Compare AND : ok
    Sequential Increment: ok
    Solid Bits : ok
    Block Sequential : ok
    Checkerboard : ok
    Bit Spread : ok
    Bit Flip : ok
    Walking Ones : ok
    Walking Zeroes : ok
```

<!-- Source EN PDF p.76, block 912 -->

memtester でエラーが見つかった場合、テストは自動的に停止して終了します。ログは次のように出力されます。

<!-- Source EN PDF p.76, block 913 -->

```text
FAILURE: 0xffffffff != 0xffffbfff at offset 0x03b7d9e4.
EXIT_FAIL_OTHERTEST
```

<!-- Source EN PDF p.76, block 914 -->

#### 3.3.5 Linux 3.10 DDR 周波数スケーリング {#335-linux-310-ddr-frequency-scaling}

<!-- Source EN PDF p.76, block 915 -->

マシンが以前に固定周波数テストを実行したことがある場合は、マシンを再起動します。そうしないと、後続の周波数スケーリング コマンドを続行できなくなります。

<!-- Source EN PDF p.76, block 916 -->

1\。フィッシングジョイを開きます。

<!-- Source EN PDF p.76, block 917 -->

2\。シリアルコンソールからsuコマンドを送信します。

<!-- Source EN PDF p.76, block 918 -->

```text
<rkxxxx:/ $> su
```

<!-- Source EN PDF p.76, block 919 -->

3\。バックステージで memtester を実行します。

<!-- Source EN PDF p.76, block 920 -->

合計容量が512MBの場合、memtesterに64MBを適用します。

<!-- Source EN PDF p.76, block 921 -->

```text
<rkxxxx:/ #> /data/memtester 64m > /data/_log.txt &
```

<!-- Source EN PDF p.76, block 922 -->

合計容量が1GBの場合、memtesterに128MBを適用します。

<!-- Source EN PDF p.77, block 923 -->

```text
<rkxxxx:/ #> /data/memtester 128m > /data/memtester_log.txt &
```

<!-- Source EN PDF p.77, block 924 -->

合計容量が2GBの場合、memtesterに256MBを適用します。

<!-- Source EN PDF p.77, block 925 -->

```text
<rkxxxx:/ #> /data/memtester 256m > /data/memtester_log.txt &
```

<!-- Source EN PDF p.77, block 926 -->

合計容量が4GBの場合、memtesterに512MBを適用します。

<!-- Source EN PDF p.77, block 927 -->

```text
<rkxxxx:/ #> /data/memtester 512m > /data/memtester_log.txt &
```

<!-- Source EN PDF p.77, block 928 -->

4\。周波数スケーリングコマンドを実行します。

<!-- Source EN PDF p.77, block 929 -->

テストマシンがサポートするDDR周波数範囲に応じて周波数を設定します。

<!-- Source EN PDF p.77, block 930 -->

例:

<!-- Source EN PDF p.77, block 931 -->

テストマシンが 200MHZ ～ 533MHz の範囲をサポートしている場合。

<!-- Source EN PDF p.77, block 932 -->

```text
<rkxxxx:/ #> echo 'a:200M-533M-1000000T' > proc/driver/ddr_ts
```

<!-- Source EN PDF p.77, block 933 -->

5\。テスト結果を確認します。テスト時間は 12 時間以上です。

<!-- Source EN PDF p.77, block 934 -->

フィッシングジョイが正常に動作するか、機械が正常に動作するかを確認します。

<!-- Source EN PDF p.77, block 935 -->

周波数スケーリングプログラムが正常に動作しているか、周波数スケーリングログが正常に出力されているかを確認します。

<!-- Source EN PDF p.77, block 936 -->

測定器が正しく動くかどうか確認。 `<rkxxxx:/ #>` ps\| memtester がまだ実行されているかどうかを確認する grep の memtester コマンド。

<!-- Source EN PDF p.77, block 937 -->

例:

<!-- Source EN PDF p.77, block 938 -->

```text
<rkxxxx:/ #> ps | grep memtester
root 14309 1730 74332 68156 0 5e980bf564 R /data/memtester
```

<!-- Source EN PDF p.77, block 939 -->

#### 3.3.6 Linux 3.10 の再起動テスト {#336-linux-310-reboot-test}

<!-- Source EN PDF p.77, block 940 -->

電卓を開き、「83991906=」と入力し、「RebootTest」をクリックします。試験時間は 12 時間以上である必要があります。

<!-- Source EN PDF p.77, block 941 -->

### 3.4 RV1108 DDR検証プロセス {#34-rv1108-ddr-verification-process}

<!-- Source EN PDF p.77, block 942 -->

#### 3.4.1 RV1108テスト ファームウェアのコンパイル {#341-rv1108-test-firmware-compile}

<!-- Source EN PDF p.77, block 943 -->

カーネルコードのメニュー設定、システムタイプを入力し、DDRテストとpm_testsを選択します。

<!-- Source EN PDF p.78, block 944 -->

```text
menuconfig
System Type --->
  [*] /sys/pm_tests/ support
  [*] DDR Test
```

<!-- Source EN PDF p.78, block 945 -->

menuconfig に [] /sys/pm_tests/ support オプションがない場合は、「Rockchip_Developer_Guide_DDR」の「DDR 周波数を修正する方法」および「カーネルで DDR 周波数スケーリング機能を有効/無効にする方法」のセクションを参照して、固定またはスケーリングされた DDR 周波数ファームウェアをコンパイルしてください。

<!-- Source EN PDF p.78, block 946 -->

#### 3.4.2 RV1108はテスト環境をセットアップしました {#342-rv1108-set-up-test-environment}

<!-- Source EN PDF p.78, block 947 -->

ストレステストとmemtester_32bitを「rv1108_ddr_test_files」ディレクトリからSDルート/ディレクトリにコピーし、カードをテストボードに差し込みます。

<!-- Source EN PDF p.78, block 948 -->

#### 3.4.3 RV1108はDR容量を検証します {#343-rv1108-verify-ddr-capacity}

<!-- Source EN PDF p.78, block 949 -->

MemTotal 容量が `<rv1108:/ #>` 猫 /proc/meminfo によってテスト機械の実際の容量に一致しているかどうか点検して下さい

<!-- Source EN PDF p.78, block 950 -->

ログ 例:

<!-- Source EN PDF p.78, block 951 -->

```text
<rv1108:/ #> cat /proc/meminfo
MemTotal: 133376 kB
```

<!-- Source EN PDF p.78, block 952 -->

64MB は 66688kB にほぼ等しい

<!-- Source EN PDF p.78, block 953 -->

128MB は 133376kB にほぼ等しい

<!-- Source EN PDF p.78, block 954 -->

256MB は 266752kB にほぼ等しい

<!-- Source EN PDF p.78, block 955 -->

512MB は 533504kB にほぼ等しい

<!-- Source EN PDF p.78, block 956 -->

システムのメモリ割り当て管理の違いにより、多少のずれは正常です。

<!-- Source EN PDF p.78, block 957 -->

#### 3.4.4 RV1108の苦境DDRの頻度テスト {#344-rv1108-fix-ddr-frequency-test}

<!-- Source EN PDF p.78, block 958 -->

1\。 DDR 周波数を修正します。

<!-- Source EN PDF p.78, block 959 -->

テストマシンがサポートする最大 DDR 周波数を設定してください。

<!-- Source EN PDF p.78, block 960 -->

例:

<!-- Source EN PDF p.78, block 961 -->

テストマシンがサポートする最大 DDR 周波数が 800MHz の場合。

<!-- Source EN PDF p.78, block 962 -->

```text
<rv1108:/ #> echo set clk_ddr 800000000 > /sys/pm_tests/clk_rate
```

<!-- Source EN PDF p.78, block 963 -->

2\。 Google StressApptest テストを行ってください。テスト時間は 12 時間以上です。

<!-- Source EN PDF p.78, block 964 -->

合計容量が 128MB の場合、stressapptest に 16MB を適用します。通常は総容量の 8 分の 1 です。

<!-- Source EN PDF p.79, block 965 -->

```text
<rv1108:/ #> /mnt/sdcard/stressapptest -s 500 -i 1 -C 1 -W --stop_on_errors -M 16
```

<!-- Source EN PDF p.79, block 966 -->

3\。テスト結果を確認します。

<!-- Source EN PDF p.79, block 967 -->

テストの最後に、マシンが正常に動作するか、stressapptest の結果が PASS または FAIL であることを確認してください。 tressapptest は 10 秒ごとにログを出力し、ログには残りのテスト時間が表示されます。完了後、結果が印刷されます。合格した場合、ステータス: PASS が表示されます。失敗した場合は、ステータス: FAIL が出力されます。

<!-- Source EN PDF p.79, block 968 -->

4\。 memtester テストを行うと、テスト時間は 12 時間以上になります。

<!-- Source EN PDF p.79, block 969 -->

合計容量が 128MB の場合、stressapptest に 16MB を適用します。通常は総容量の 8 分の 1 です。

<!-- Source EN PDF p.79, block 970 -->

```text
<rv1108:/ #> /mnt/sdcard/memtester_32bit 16m
```

<!-- Source EN PDF p.79, block 971 -->

5\。テスト結果を確認します。

<!-- Source EN PDF p.79, block 972 -->

テストの最後に、マシンが正しく動作するかどうか、および memtester がエラーを報告するかどうかを確認してください。 DDR テスト ファイル内の memtester が変更されており、テスト プロセスでエラーが見つかった場合は自動的に停止されます。 memtester が 12 時間以上実行されている場合は、テスト プロセスでエラーが見つからなかったことを示します。

<!-- Source EN PDF p.79, block 973 -->

memtester はエラーを検出しなかった場合、次のログを出力し続けます。

<!-- Source EN PDF p.79, block 974 -->

```text
Loop 10:
     Stuck Address : ok
     Random Value : ok
     Compare XOR : ok
     Compare SUB : ok
     Compare MUL : ok
     Compare DIV : ok
     Compare OR : ok
     Compare AND : ok
     Sequential Increment: ok
     Solid Bits : ok
     Block Sequential : ok
     Checkerboard : ok
     Bit Spread : ok
     Bit Flip : ok
     Walking Ones : ok
     Walking Zeroes : ok
```

<!-- Source EN PDF p.79, block 975 -->

memtester でエラーが見つかった場合、テストは自動的に停止して終了します。ログは次のように出力されます。

<!-- Source EN PDF p.79, block 976 -->

```text
FAILURE: 0xffffffff != 0xffffbfff at offset 0x03b7d9e4.
EXIT_FAIL_OTHERTEST
```

<!-- Source EN PDF p.80, block 977 -->

#### 3.4.5 RV1108 DDRの頻度スケーリング {#345-rv1108-ddr-frequency-scaling}

<!-- Source EN PDF p.80, block 978 -->

マシンが以前に固定周波数テストを実行したことがある場合は、マシンを再起動します。そうしないと、後続の周波数スケーリング コマンドを続行できなくなります。

<!-- Source EN PDF p.80, block 979 -->

1\。バックステージで memtester を実行します。

<!-- Source EN PDF p.80, block 980 -->

合計容量が128MBの場合、memtesterに16MBを適用します。通常は総容量の 8 分の 1 です。

<!-- Source EN PDF p.80, block 981 -->

```text
<rv1108:/ #> /mnt/sdcard/memtester_32bit 16m > /data/memtester_log.txt &
```

<!-- Source EN PDF p.80, block 982 -->

2\。周波数スケーリングコマンドを実行します。

<!-- Source EN PDF p.80, block 983 -->

テストの周波数範囲は、400MHz から機械の最大周波数までです。

<!-- Source EN PDF p.80, block 984 -->

例:

<!-- Source EN PDF p.80, block 985 -->

DDR を実行するテスト マシンの最大周波数は 800MHz です。

<!-- Source EN PDF p.80, block 986 -->

```text
<rv1108:/ #> echo 'a:400M-800M-1000000T' > proc/driver/ddr_ts
```

<!-- Source EN PDF p.80, block 987 -->

3\。テスト結果を確認します。テスト時間は 12 時間以上です。

<!-- Source EN PDF p.80, block 988 -->

機械が正常に動作するかを確認します。

<!-- Source EN PDF p.80, block 989 -->

DDR周波数スケーリングプログラムが正常に動作しているか、周波数スケーリングログが正常に出力されているかを確認します。

<!-- Source EN PDF p.80, block 990 -->

測定器が正しく動くかどうか確認。 `<rkxxxx:/ #>` ps\| memtester がまだ実行されているかどうかを確認する grep の memtester コマンド。

<!-- Source EN PDF p.80, block 991 -->

例:

<!-- Source EN PDF p.80, block 992 -->

```text
<rkxxxx:/ #> ps | grep memtester
root 14309 1730 74332 68156 0 5e980bf564 R /data/memtester
```

<!-- Source EN PDF p.80, block 993 -->

#### 3.4.6 RV1108の再起動テスト {#346-rv1108-reboot-test}

<!-- Source EN PDF p.80, block 994 -->

1108 独自の再起動機能を使用できます: メニュー -> デバッグ -> 再起動テスト

<!-- Source EN PDF p.80, block 995 -->

### 3.5 RK3308 DDR検証プロセス {#35-rk3308-ddr-verification-process}

<!-- Source EN PDF p.80, block 996 -->

#### 3.5.1 RK3308はDR容量を検証します {#351-rk3308-verify-ddr-capacity}

<!-- Source EN PDF p.80, block 997 -->

MemTotal 容量が `<rk3308:/ #>` 猫 /proc/meminfo によってテスト機械の実際の容量に一致しているかどうか点検して下さい

<!-- Source EN PDF p.80, block 998 -->

ログ 例:

<!-- Source EN PDF p.81, block 999 -->

```text
<rk3308:/ #> cat /proc/meminfo
MemTotal: 246832 kB
MemFree: 201800 kB
```

<!-- Source EN PDF p.81, block 1000 -->

64MB は 66688kB にほぼ等しい

<!-- Source EN PDF p.81, block 1001 -->

128MB は 133376kB にほぼ等しい

<!-- Source EN PDF p.81, block 1002 -->

256MB は 266752kB にほぼ等しい

<!-- Source EN PDF p.81, block 1003 -->

512MB は 533504kB にほぼ等しい

<!-- Source EN PDF p.81, block 1004 -->

システムのメモリ割り当て管理の違いにより、多少のずれは正常です。

<!-- Source EN PDF p.81, block 1005 -->

#### 3.5.2 RK3308の苦境DDRの頻度テスト {#352-rk3308-fix-ddr-frequency-test}

<!-- Source EN PDF p.81, block 1006 -->

3308はDDR周波数スケーリングをサポートしていないため、初期化中にローダーによって設定された周波数が変更されず、後で変更されません。 最大周波数のローダーを使用してください。 DDR3は800MHzローダー、DDR2とLPDDR2を選択してください533MHzローダー.

<!-- Source EN PDF p.81, block 1007 -->

1\。 memtester テストを行うと、テスト時間は 12 時間以上になります。

<!-- Source EN PDF p.81, block 1008 -->

まず、テスト ファイルが存在するかどうかを確認する必要があります。

<!-- Source EN PDF p.81, block 1009 -->

```text
<rk3308:/ #> ls usr/bin/memtester
usr/bin/memtester
```

<!-- Source EN PDF p.81, block 1010 -->

memtester ファイルが存在する場合、テストコマンドは次のようになります。 (合計容量が 128MB の場合、memtester には 16MB を適用します。通常は合計容量の 1/8 です。)

<!-- Source EN PDF p.81, block 1011 -->

```text
<rk3308:/ #> memtester 16m > /data/memtester_log.txt &
```

<!-- Source EN PDF p.81, block 1012 -->

実験ファイルが存在しない場合は、ADBツールから/data/ディレクトリへmemtester_32bit.32bit(またはmemtester_64bit.64bit)ファイルをプッシュしてください。(Linux-32システムはmemtester_32bit.32bit、Linux-64システムがmemtester_64bit.64bitを選択します)

<!-- Source EN PDF p.81, block 1013 -->

Linux-32 システムコマンド:

<!-- Source EN PDF p.81, block 1014 -->

```text
adb push \*file path*\memtester_32bit.32bit data/memtester
```

<!-- Source EN PDF p.81, block 1015 -->

Linux-64 システムコマンド:

<!-- Source EN PDF p.81, block 1016 -->

```text
adb push \*file path*\memtester_64bit.64bit data/memtester
```

<!-- Source EN PDF p.81, block 1017 -->

権限の変更:

<!-- Source EN PDF p.81, block 1018 -->

```text
<rk3308:/ #> chmod 777 /data/memtester
```

<!-- Source EN PDF p.81, block 1019 -->

Memtester のテスト コマンドは次のとおりです: (総容量が 128MB の場合、memtester に 16MB を適用します。通常は総容量の 8 分の 1)。

<!-- Source EN PDF p.82, block 1020 -->

```text
<rk3308:/ #> /data/memtester 16m > /data/memtester_log.txt &
```

<!-- Source EN PDF p.82, block 1021 -->

2\。テスト結果を確認します。

<!-- Source EN PDF p.82, block 1022 -->

テストの最後に、マシンが正常に動作するかどうかを確認します。

<!-- Source EN PDF p.82, block 1023 -->

memtester がエラーを報告するかどうかを確認します: (エラーが見つかった場合、memtester は == 停止しない== ので、すべての出力を確認する必要があることに注意してください。)

<!-- Source EN PDF p.82, block 1024 -->

memtester はエラーを検出しなかった場合、次のログを出力し続けます。

<!-- Source EN PDF p.82, block 1025 -->

```text
Loop 1:
  Stuck Address : ok
  Random Value : ok
  Compare XOR : ok
  Compare SUB : ok
  Compare MUL : ok
  Compare DIV : ok
  Compare OR : ok
  Compare AND : ok
  Sequential Increment: ok
  Solid Bits : ok
  Block Sequential : ok
  Checkerboard : ok
  Bit Spread : ok
  Bit Flip : ok
  Walking Ones : ok
  Walking Zeroes : ok
  8-bit Writes : ok
  16-bit Writes : ok
```

<!-- Source EN PDF p.82, block 1026 -->

memtester でエラーが見つかった場合、自動停止しません。ログは次のように出力されます。

<!-- Source EN PDF p.82, block 1027 -->

```text
Loop 92:
  Stuck Address : ok
  Random Value : FAILURE: 0x37fe0f4190f6b999 != 0x37fe0f4196f6b999 at offset
0x0027a958.
FAILURE: 0x2823d0d6f62a4b01 != 0x2823d0d6f02a4b01 at offset 0x0027a958.
  Compare XOR : FAILURE: 0x4c4f418e764340e8 != 0x4c4f418e704340e8 at offset
0x0027a958.
  Compare SUB : FAILURE: 0x2856fb8ee22bd230 != 0xfe5ee503ee2bd230 at offset
0x0027a958.
  Compare MUL : FAILURE: 0x00000000 != 0x00000001 at offset 0x0027a958.
  Compare DIV : FAILURE: 0xefb2eceaffbf9604 != 0xefb2eceaffbf9605 at offset
0x0027a958.
  Compare OR : FAILURE: 0xcbb2a0e8cfbb8200 != 0xcbb2a0e8cfbb8201 at offset
0x0027a958.
  Compare AND : Sequential Increment: ok
  Solid Bits : ok
  Block Sequential : ok
  Checkerboard : ok
  Bit Spread : ok
  Bit Flip : ok
Walking Ones : ok
Walking Zeroes : ok
8-bit Writes : ok
16-bit Writes : ok
```

<!-- Source EN PDF p.83, block 1029 -->

3\。 Google StressApptest テストを行ってください。テスト時間は 12 時間以上です。

<!-- Source EN PDF p.83, block 1030 -->

まず、テスト ファイルが存在するかどうかを確認する必要があります。

<!-- Source EN PDF p.83, block 1031 -->

```text
<rk3308:/ #> ls usr/bin/stressapptest
usr/bin/stressapptest
```

<!-- Source EN PDF p.83, block 1032 -->

tressapptest ファイルが存在する場合、テスト コマンドは次のとおりです。 (合計容量が 256MB の場合、stressapptest に 32MB を適用します。通常は合計容量の 1/8 です。テスト時間は -s の後のパラメーターによって制御されます。その uint は秒です。次のコマンドは 24 時間テストします。)

<!-- Source EN PDF p.83, block 1033 -->

```text
<rk3308:/ #> stressapptest -s 86400 -i 4 -C 4 -W --stop_on_errors -M 32
```

<!-- Source EN PDF p.83, block 1034 -->

実験ファイルが存在しない場合は、ADBツールから/data/ディレクトリへstressapptest_32bit(またはstressapptest_64bit)ファイルをプッシュします。(Linux-32システムはstressapptest_32bit、Linux-64システムがstressapptest_64bitを選択します。)

<!-- Source EN PDF p.83, block 1035 -->

Linux-32 システムコマンド:

<!-- Source EN PDF p.83, block 1036 -->

```text
adb push \*file path*\stressapptest_32bit data/stressapptest
```

<!-- Source EN PDF p.83, block 1037 -->

Linux-64 システムコマンド:

<!-- Source EN PDF p.83, block 1038 -->

```text
adb push \*file path*\stressapptest_64bit data/stressapptest
```

<!-- Source EN PDF p.83, block 1039 -->

権限の変更:

<!-- Source EN PDF p.83, block 1040 -->

```text
<rk3308:/ #> chmod 777 /data/stressapptest
```

<!-- Source EN PDF p.83, block 1041 -->

Stressapptest テスト コマンドは次のとおりです。 (合計容量が 256MB の場合、stressapptest に 32MB を適用します。通常は合計容量の 8 分の 1 です。以下はマシンを 24 時間コピーするためのコマンドです。)

<!-- Source EN PDF p.83, block 1042 -->

```text
<rk3308:/ #> /data/stressapptest -s 86400 -i 4 -C 4 -W --stop_on_errors -M 32
```

<!-- Source EN PDF p.83, block 1043 -->

4\。テスト結果を確認します。

<!-- Source EN PDF p.83, block 1044 -->

テスト終了後、機械が正常に動作するかご確認ください。

<!-- Source EN PDF p.83, block 1045 -->

tressapptest の結果が PASS または FAIL であることを確認します。 tressapptest は 10 秒ごとにログを出力し、ログには残りのテスト時間が表示されます。完了後、結果が印刷されます。合格した場合、ステータス: PASS が表示されます。失敗した場合は、ステータス: FAIL が出力されます。

<!-- Source EN PDF p.84, block 1046 -->

#### 3.5.3 RK3308はテストを中断します {#353-rk3308-suspend-test}

<!-- Source EN PDF p.84, block 1047 -->

中断テストは、カーネルが自動ウェイクアップ機能を有効にする必要があります。 "rk3308. dtsi"ファイルを開き、rockchip_suspendのノードをビット単位で探すか、RKPM_TIMEOUT_WAKEUP_EN 次のようにします。

<!-- Source EN PDF p.84, block 1048 -->

```text
rockchip_suspend: rockchip-suspend {
                ...
                rockchip,wakeup-config = <
                        (0
                        | RKPM_GPIO0_WAKEUP_EN
                        | RKPM_TIMEOUT_WAKEUP_EN
                        )
                >;
        };
```

<!-- Source EN PDF p.84, block 1049 -->

ファームウェアをコンパイルした後、サスペンド テスト用のスクリプトを使用することをお勧めします。まず、テスト ファイルが存在するかどうかを確認する必要があります。

<!-- Source EN PDF p.84, block 1050 -->

```text
<rk3308:/ #> ls rockchip_test/rockchip_test.sh
rockchip_test/rockchip_test.sh
```

<!-- Source EN PDF p.84, block 1051 -->

テストファイルが存在する場合、テストコマンドは次のようになります。

<!-- Source EN PDF p.84, block 1052 -->

```text
<rk3308:/ #> /rockchip_test/rockchip_test.sh
...
please input your test moudle: //the serial console first input 8<enter>, then 1<enter>
8
1
```

<!-- Source EN PDF p.84, block 1053 -->

テストファイルがない場合は、シリアルコンソールから直接コマンドを入力してサスペンドテストを行うこともできます。コマンドは次のとおりです。

<!-- Source EN PDF p.84, block 1054 -->

```text
<rk3308:/ #> while true; do echo mem > /sys/power/state; sleep 5; done
```

<!-- Source EN PDF p.84, block 1055 -->

テスト時間は 12 時間以上で、マシンが正常に動作するかどうかを確認します。

<!-- Source EN PDF p.84, block 1056 -->

#### 3.5.4 RK3308の再起動テスト {#354-rk3308-reboot-test}

<!-- Source EN PDF p.84, block 1057 -->

3308 テスト スクリプトによる再起動テストを行うことをお勧めします。まず、テスト ファイルが存在するかどうかを確認する必要があります。

<!-- Source EN PDF p.84, block 1058 -->

```text
<rk3308:/ #> ls rockchip_test/rockchip_test.sh
rockchip_test/rockchip_test.sh
```

<!-- Source EN PDF p.84, block 1059 -->

テストファイルが存在する場合、再起動コマンドは次のとおりです。

<!-- Source EN PDF p.85, block 1060 -->

```text
<rk3308:/ #> /rockchip_test/rockchip_test.sh
...
please input your test moudle: //the serial console input 13<enter>
13
```

<!-- Source EN PDF p.85, block 1061 -->

テスト ファイルがない場合は、auto_reboot_test.sh ファイルを /data/ ディレクトリにプッシュします。

<!-- Source EN PDF p.85, block 1062 -->

```text
adb push \*file path*\auto_reboot_test.sh data/.
```

<!-- Source EN PDF p.85, block 1063 -->

権限の変更:

<!-- Source EN PDF p.85, block 1064 -->

```text
<rk3308:/ #> chmod 777 /data/auto_reboot_test.sh
```

<!-- Source EN PDF p.85, block 1065 -->

再起動コマンドは次のとおりです。

<!-- Source EN PDF p.85, block 1066 -->

```text
<rk3308:/ #> /data/auto_reboot_test.sh
```

<!-- Source EN PDF p.85, block 1067 -->

テスト時間は 12 時間以上で、マシンが正常に動作するかどうかを確認します。

<!-- Source EN PDF p.86, block 1068 -->

## 4. . Chapter-4 RockchipDDR DQアイツールユーザーガイド {#4-chapter-4-rockchip-ddr-dq-eye-tool-user-guide}

<!-- Source EN PDF p.86, block 1069 -->

### 4.1 2D 目をスキャンする {#41-scan-2d-eye}

<!-- Source EN PDF p.86, block 1070 -->

#### 4.1.1 利用可能なプラットフォーム {#411-available-platforms}

<!-- Source EN PDF p.86, block 1071 -->

RK3528, RK3562, RK3566, RK3568, RK3588，RK3576

<!-- Source EN PDF p.86, block 1072 -->

#### 4.1.2 使用方法 {#412-how-to-use}

<!-- Source EN PDF p.86, block 1073 -->

loader は、eye_scan ddr bin に "eyescan" という名前の rkbin/bin/rkxx ディレクトリ (通常の ddr bin ディレクトリと同じ) で、 rkbin/bin/rk35/rk3568_ddr_1560MHz_eyescan_v1.16.bin のような名前で 'eyescan' をマージする必要があります。 ローダーをマージする方法の詳細については、「DDR Developer Guide」セクションを参照してください。

<!-- Source EN PDF p.86, block 1074 -->

別の周波数でddrbinが必要な場合は、 rkbin/tools/ddrbin_tool を使用して、eye_scan ddr binの周波数を変更し、 loader をマージしてください。 ddrbin_tool の使用方法の詳細については、rkbin/tools/ddrbin_tool_user_guide.txtを参照してください。

<!-- Source EN PDF p.86, block 1075 -->

Maskrom モードに入り、RKDevTool を通じてローダーをダウンロードします。結果はシリアルポート経由で出力されます。ローダーは DDR 2D アイのスキャン後に自動的に停止するため、ツールは失敗を示すメッセージを表示します。

<!-- Source EN PDF p.86, block 1076 -->

![ソース技術図 - PDF 86](/docs/rockchip-ddr/assets/en-p86-figure1.webp)

<!-- Source EN PDF p.86, block 1077 -->

ローダーはローダー モードで正常にダウンロードされます。したがって、2D アイをスキャンし、起動するたびに停止し、結果もシリアル ポート経由で出力されます。ブートは正常にシステムに入ることができません。回復するには、maskrom モードに入り、通常のローダーをダウンロードしてください。

<!-- Source EN PDF p.87, block 1078 -->

##### 4.1.2.1 結果の分析 {#4121-result-analysis}

<!-- Source EN PDF p.87, block 1079 -->

各ステップの遅延は 2D アイログの先頭に出力されます。単位は fs (0.001ps) です。たとえば、下図の 1 行目の「単位: 1913 fs」は、各ステップが 1.913 ps であることを意味します。

<!-- Source EN PDF p.87, block 1080 -->

2 行目の「margin: rx:22-8,tx:26-32」は、読み取り方向のセットアップ/ホールド タイム マージンが少なくともそれぞれ 22step/8step 必要であることを意味します。ライト方向のセットアップ/ホールド時間マージンはそれぞれ少なくとも 26step/32step 必要です。この値は、周波数に応じてソフトウェア アイ ダイアグラム上の ps からステップ単位に変換されています。以下の図に示すように、rx 信号の最小セットアップ時間とホールド時間の要件は、rx dq0 アイ ダイアグラム上で「\|」で囲まれています。セットアップタイム22ステップ、ホールドタイム8ステップによる。右側の「[33 ~ -1 ~-35]」は、この vref ではセットアップ タイムが 33 ステップ、ホールド タイムが 35 ステップであることを意味します。これは、rx に必要な最小 22 ステップ/8 ステップ マージンと比較して、セットアップ時間には 33-22=11 ステップの追加マージンがあり、ホールド時間にはさらに 35-8=27 ステップのマージンがあることがわかります。

<!-- Source EN PDF p.87, block 1081 -->

![ソース技術図 — PDF 87](/docs/rockchip-ddr/assets/en-p87-figure1.webp)

<!-- Source EN PDF p.87, block 1082 -->

上の図は、単一の DQ アイの結果を示しています。

<!-- Source EN PDF p.87, block 1083 -->

左側の「vref」は、この基準電圧でのアイ幅に対応します。 「vref」の前の「`*`」は、最も広いアイ幅がこの基準電圧であることを示し、「+」は現在のファームウェアで使用される基準電圧です。 「vref」値は正確ではありません。実際の内部値は、この値に最も近い利用可能な値になります。たとえば、上の図の 30.4% では、実際の内部利用可能な値は 30.2% であり、実際の実効値は 30.2% になります。

<!-- Source EN PDF p.87, block 1084 -->

真ん中の「-」は無効な位相点です。 「」は有効な位相点です。 「+」はデフォルトのサンプリングポイントです。 '\|' range は、実際のセットアップ/ホールド時間に必要な最小マージン範囲です。左端の「+」は信号のセットアップ時間マージン、右端の「`*`」は信号のホールド時間マージンです。実際の有効なアイ ダイアグラムが '\|' 内のポイントまで押されたとき範囲の場合、「o」に置き換えられます。 「o」の表示は、信号マージンが不十分であることを示します。以下に示すように:

> ソースのタイポグラフィ: PDF 自体のこの段落には 2 つの空の引用符付きマーカーがあります。最後の文では `*` が使用され、対応する中国語の段落でも `*` が使用されます。ロシア語翻訳では、この明示的な編集上の帰属とともに、これら 2 つのマーカーは `*` として読み取られます。ツールの出力に対して検証します。

<!-- Source EN PDF p.88, block 1085 -->

![ソース技術図 - PDF 88](/docs/rockchip-ddr/assets/en-p88-figure1.webp)

<!-- Source EN PDF p.88, block 1086 -->

右図の「[]」内のデータは左から右に左目幅境界、中央値、右目幅境界、総目幅です。

<!-- Source EN PDF p.88, block 1087 -->

![ソース技術図 - PDF 88](/docs/rockchip-ddr/assets/en-p88-figure2.webp)

<!-- Source EN PDF p.88, block 1088 -->

上の図は、マージされたすべての DQ のアイ結果を示しています。

<!-- Source EN PDF p.89, block 1089 -->

![ソース技術図 — PDF 89](/docs/rockchip-ddr/assets/en-p89-figure1.webp)

編集可能なスクリーンショットの転写 (元のフィールドと値):

| cs0 RD | フィールド | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 | 12 | 13 | 14 | 15 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| マックスアイ | 左 | -42 | -42 | -44 | -46 | -39 | -44 | -44 | -39 | -45 | -44 | -47 | -44 | -46 | -47 | -44 | -49 |
| マックスアイ | 真ん中 | 0 | 0 | -2 | -4 | 1 | -2 | -3 | 0 | 3 | 3 | 0 | 3 | 3 | 1 | 2 | -1 |
| マックスアイ | そうだよ | 41 | 43 | 39 | 38 | 42 | 40 | 38 | 40 | 51 | 51 | 48 | 51 | 52 | 50 | 49 | 47 |
| マックスアイ | 範囲 | 83 | 85 | 83 | 84 | 81 | 84 | 82 | 79 | 96 | 95 | 95 | 95 | 98 | 97 | 93 | 96 |
| 現在の目 | 左 | -39 | -44 | -44 | -43 | -39 | -44 | -41 | -39 | -44 | -43 | -45 | -41 | -45 | -46 | -40 | -47 |
| 現在の目 | 真ん中 | 0 | -1 | -2 | -1 | 1 | -2 | 0 | 0 | 3 | 4 | 1 | 5 | 3 | 2 | 6 | 0 |
| 現在の目 | そうだよ | 38 | 41 | 39 | 40 | 41 | 40 | 40 | 40 | 51 | 52 | 48 | 52 | 52 | 51 | 52 | 48 |
| 現在の目 | 範囲 | 77 | 85 | 83 | 83 | 80 | 84 | 81 | 79 | 95 | 95 | 93 | 93 | 97 | 97 | 92 | 95 |

<!-- Source EN PDF p.89, block 1090 -->

すべての単一 DQ アイの結果を確認するために、上の図はすべての単一 DQ アイの結果を要約しています。

<!-- Source EN PDF p.89, block 1091 -->

"max eye" は、左目の幅境界、中間値、右目の幅境界、および最も広い目の幅("+")の合計目幅("+")を DQ にリストします。左から右へは、DQ0、DQ1 の値です。

<!-- Source EN PDF p.89, block 1092 -->

「current eye」には、現在使用されている vref (「`*`」でマークされた vref) のアイ幅の結果がリストされます。 「max eye」と同様の印刷形式。

> ソースの矛盾: 前の段落では * を最大幅 Vref に割り当て、+ を現在の Vref に割り当てていますが、ここでの最大/電流の説明ではこれらの記号が逆になっています。両方のステートメントは保持されます。実際のツールのバージョンと出力を確認します。

<!-- Source EN PDF p.89, block 1093 -->

最終結果: アイ ダイアグラム ログの最後に「all result: pass」が出力され、すべての dq マージンが要件を満たしていることが示されます。そうでない場合は、「all result: err」が出力されます。

<!-- Source EN PDF p.89, block 1094 -->

### 4.2 1D 目をスキャンする {#42-scan-1d-eye}

<!-- Source EN PDF p.89, block 1095 -->

vref の次元が追加されるため、2D アイをサポートするプラットフォームについては、最初に 2D アイをスキャンしてください。特別な要件がない限り、1D eye が使用されます。

<!-- Source EN PDF p.89, block 1096 -->

#### 4.2.1 利用可能なプラットフォーム {#421-available-platforms}

<!-- Source EN PDF p.89, block 1097 -->

RV1109, RV1126, RK3566, RK3568, RK3528, RK3562

<!-- Source EN PDF p.89, block 1098 -->

#### 4.2.2 使用方法 {#422-how-to-use}

<!-- Source EN PDF p.89, block 1099 -->

##### 4.2.2.1 事前準備 {#4221-preliminary-preparation}

<!-- Source EN PDF p.89, block 1100 -->

1\. DDR binバージョン(RV1126はV1.09以上、RK3568/RK3566はV1.07以上が必要です)を確認してください。バージョンが低すぎる場合は、rkbinプロジェクトを更新してください。

<!-- Source EN PDF p.89, block 1101 -->

2\。 U-Boot プロジェクトをコンパイルする前に、プロジェクトのルート ディレクトリで menuconfig を開き、「コマンド ライン インターフェイス」を入力し、「ddr テスト ツールを有効にする」を設定して、コンパイル設定を保存します (Rockchip DDR DQ eye ツールは DDR テスト ツールに統合されています)。

<!-- Source EN PDF p.90, block 1102 -->

![ソース技術図 - PDF 90](/docs/rockchip-ddr/assets/en-p90-figure1.webp)

編集可能なスクリーンショットの転写 (元のフィールドと値):

```text
[ ] Enable memtester for ddr
[*] Enable ddr test tool
    Misc commands --->
```

<!-- Source EN PDF p.90, block 1103 -->

3\。 U-Boot プロジェクトをコンパイルし、ローダーと uboot をダウンロードします (詳細については、UBOOT ドキュメントの関連する章を参照してください)。

<!-- Source EN PDF p.90, block 1104 -->

4\. ボードのシリアルポートをホストコンピュータにテストするために接続し、ボードとホストコンピューターがシリアルポートを介して正常に通信できるようにします。 ボードが電源を入れていると、ホストコンピューターはU-Boot("`<INTERRUPT>`")でボードがU-Bootに滞在していることを示して、長時間Ctrl + Cを押します。

<!-- Source EN PDF p.90, block 1105 -->

![ソース技術図 - PDF 90](/docs/rockchip-ddr/assets/en-p90-figure2.webp)

編集可能なスクリーンショットの転写 (元のフィールドと値):

```text
hclk_top 150000 KHz
pclk_top 100000 KHz
aclk_perimid 300000 KHz
hclk_perimid 150000 KHz
pclk_pmu 100000 KHz
Net: eth0: ethernet@fe010000
Hit key to stop autoboot('CTRL+C'): 0
=> <INTERRUPT>
=> <INTERRUPT>
=> <INTERRUPT>
```

<!-- Source EN PDF p.90, block 1106 -->

##### 4.2.2.2 U-Boot での DDR DQ 読み取りおよび書き込みアイの表示 {#4222-view-ddr-dq-read-and-write-eye-in-u-boot}

<!-- Source EN PDF p.90, block 1107 -->

U-Boot にコマンドを入力します

<!-- Source EN PDF p.90, block 1108 -->

```text
ddr_dq_eye <DDR frequency in MHz>
```

<!-- Source EN PDF p.90, block 1109 -->

パラメータ`<DDR frequency in MHz>`は、DQ eye、MHz、左ブランク時に最高周波数にデフォルト表示するDDRクロック周波数を指定します。

<!-- Source EN PDF p.90, block 1110 -->

例: DDR クロック周波数が 1056MHz のときに DQ アイを表示し、コマンドを入力します

<!-- Source EN PDF p.90, block 1111 -->

```text
ddr_dq_eye 1056
```

<!-- Source EN PDF p.90, block 1112 -->

例: 最高クロック周波数で DDR の DQ アイを表示し、コマンドを入力します。

<!-- Source EN PDF p.90, block 1113 -->

```text
ddr_dq_eye
```

<!-- Source EN PDF p.91, block 1114 -->

##### 4.2.2.3 結果の分析 {#4223-result-analysis}

<!-- Source EN PDF p.91, block 1115 -->

![ソース技術図 — PDF 91](/docs/rockchip-ddr/assets/en-p91-figure1.webp)

<!-- Source EN PDF p.91, block 1116 -->

![ソース技術図 — PDF 91](/docs/rockchip-ddr/assets/en-p91-figure2.webp)

<!-- Source EN PDF p.91, block 1117 -->

ツールには、最初にツールのバージョン、DDR タイプ、および周波数が表示されます。

<!-- Source EN PDF p.92, block 1118 -->

このツールは各CSのリードアイとライトアイを表示します

<!-- Source EN PDF p.92, block 1119 -->

アイダイアグラムでは、「-」マークの位置が目の外側、「`*`」マークの位置が目の内側、「\|」の位置が目の中にあります。マークはサンプリングポイントです

<!-- Source EN PDF p.92, block 1120 -->

右側には、左のマージンと右マージン(Margin_L、Margin_R)、サンプル位置、目の幅が表示されます。 正方形ブラケットは最低の目の幅の限界に会わない目の幅を(図で示したように目DQ0を読みました)印を付けます

<!-- Source EN PDF p.92, block 1121 -->

このツールは、読み取りアイと最後に書き込みアイの最小アイ幅、および最小アイ幅制限 (同様の周波数を選択) を表示します。

<!-- Source EN PDF p.92, block 1122 -->

#### 4.2.3 DDR DQ 最小アイ幅制限 {#423-ddr-dq-min-eye-width-limit}

<!-- Source EN PDF p.92, block 1123 -->

このドキュメントは、デモ テストと関連プロジェクトの経験に基づいて、DDR DQ の最小読み取りおよび書き込みアイ幅を制限します。最小の読み取りまたは書き込みアイ幅がこの制限を満たさない場合、DDR の動作が不安定になる可能性があります。

<!-- Source EN PDF p.92, block 1124 -->

DDR DQ のアイ幅の最小制限を満たすということは、DDR DQ のアイ幅が現在の設計では比較的信頼できることを示すだけです。ただし、DDR の関連設計に他に問題がないわけではありません。実際の使用要件に応じて、さらなる信頼性テストを実施してください。

<!-- Source EN PDF p.92, block 1125 -->

##### 4.2.3.1 RV1126 {#4231-rv1126}

<!-- Source EN PDF p.92, block 1126 -->

| DDRタイプ | DDR CLK周波数 | 最小読み取りアイ幅制限 | 最小書き込みアイ幅制限 |
|---|---|---|---|
| LPDDR4 | 1056MHz | 12 | 13 |
| LPDDR4 | 924MHz | 15 | 15 |
| DDR4 | 1056MHz | 13 | 9 |
| DDR4 | 924MHz | 15 | 11 |
| LPDDR3 | 1056MHz | 15 | 13 |
| LPDDR3 | 924MHz | 16 | 15 |
| DDR3 | 1056MHz | 14 | 14 |
| DDR3 | 924MHz | 17 | 17 |

<!-- Source EN PDF p.93, block 1127 -->

##### 4.2.3.2 RK3568/RK3566 {#4232-rk3568rk3566}

<!-- Source EN PDF p.93, block 1128 -->

| DDRタイプ | DDR CLK周波数 | 最小読み取りアイ幅制限 | 最小書き込みアイ幅制限 |
|---|---|---|---|
| LPDDR4 | 1560MHz | 25 | 24 |
| LPDDR4 | 1184MHz | 30 | 29 |
| DDR4 | 1560MHz | 30 | 22 |
| DDR4 | 1184MHz | 32 | 26 |
| LPDDR3 | 1184MHz | 34 | 25 |
| LPDDR3 | 1056MHz | 39 | 28 |
| DDR3 | 1184MHz | 32 | 31 |
| DDR3 | 1056MHz | 39 | 34 |

<!-- Source EN PDF p.94, block 1129 -->

## 5. .. Chapter-5 RockchipDDR帯域幅ツール利用ガイド {#5-chapter-5-rockchip-ddr-bandwidth-tool-usage-guide}

<!-- Source EN PDF p.94, block 1130 -->

### 5.1 用語の説明 {#51-terminology-explanation}

<!-- Source EN PDF p.94, block 1131 -->

この文書に含まれる主な用語は次のように説明されています。

<!-- Source EN PDF p.94, block 1132 -->

モニター: さまざまな DDR コマンドを監視し、統計を収集する機能。

<!-- Source EN PDF p.94, block 1133 -->

### 5.2 ツールの取得 {#52-tool-acquisition}

<!-- Source EN PDF p.94, block 1134 -->

```text
https://redmine.rock-chips.com/documents/49 -> DDR Related Materials_VerX.XX.7z -> Tools ->DDR Bandwidth Tool
```

<!-- Source EN PDF p.94, block 1135 -->

### 5.3 プラットフォームのサポート {#53-platform-support}

<!-- Source EN PDF p.94, block 1136 -->

次のコマンドを使用して、サポートされているプラットフォームを取得できます。

<!-- Source EN PDF p.94, block 1137 -->

```text
# rk-msch-probe_vx.xx -h
```

<!-- Source EN PDF p.94, block 1138 -->

次の情報が出力されます (サポートされている特定のプラットフォームについてはツールのバージョンを確認してください)。

<!-- Source EN PDF p.94, block 1139 -->

```text
Usage: [-c chip_name -d msecs -f freq -h help]
-c <chip_name>:
'rk312x' include rk3126,rk3128 and px3se
'rk322x' include rk3128h,rk3228a,rk3228b and rk3229
...
[option] -d <msecs>: Sets the sampling interval in milliseconds.
[option] -f <freq>: Specifies the mean current DDR frequency in MHz.
[option] -h: Displays help information.
```

<!-- Source EN PDF p.94, block 1140 -->

### 5.4 パラメータの説明 {#54-parameter-description}

<!-- Source EN PDF p.94, block 1141 -->

DDR帯域幅テストツール(rk_msch_probe_vx.xx)は、以下のパラメータをサポートしています。

<!-- Source EN PDF p.94, block 1142 -->

-c: チップ名。現在のプラットフォームがサポートされていることを確認したら、チップ名 (例: rk3326) を入力します。

<!-- Source EN PDF p.94, block 1143 -->

-d: 監視間隔時間 (ミリ秒単位)、オプション。指定しない場合、デフォルトは 1000ms です。

<!-- Source EN PDF p.94, block 1144 -->

-f: 現在の DDR 周波数 (MHz 単位)、オプション。各監視時間セグメント中に、ツールは DDR 周波数の取得を試みます。失敗した場合は、現在の DDR 周波数を入力する必要があります。

<!-- Source EN PDF p.94, block 1145 -->

最初に固定の DDR 周波数を設定する必要があることに注意してください。そうしないと、DDR 周波数が変更される可能性があります。

<!-- Source EN PDF p.95, block 1146 -->

誤って結果が生じる。 -t test_loop: ツールが終了した後、テストループの数を指定します。デフォルトでは、それは無期限に実行されます。

<!-- Source EN PDF p.95, block 1147 -->

-h: 助けてください。

<!-- Source EN PDF p.95, block 1148 -->

### 5.5 使用条件 {#55-usage-conditions}

<!-- Source EN PDF p.95, block 1149 -->

DMC の devfreq 知事は 'dmc_ondemand' はできません。次のコマンドを実行することで、'userspace' に切り替えることをお勧めします。

<!-- Source EN PDF p.95, block 1150 -->

```text
# echo userspace > /sys/class/devfreq/dmc/governor
```

<!-- Source EN PDF p.95, block 1151 -->

次に、固定 DDR 周波数を設定します。たとえば、DDR 周波数を 780MHz に設定します。

<!-- Source EN PDF p.95, block 1152 -->

```text
# echo 780000000 > /sys/class/devfreq/dmc/userspace/set_freq
```

<!-- Source EN PDF p.95, block 1153 -->

ツールのテスト中に次の出力が表示された場合は、上記の使用条件が満たされていないことを意味します。

<!-- Source EN PDF p.95, block 1154 -->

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

<!-- Source EN PDF p.95, block 1155 -->

### 5.6 出力の説明 {#56-output-explanation}

<!-- Source EN PDF p.95, block 1156 -->

rk_msch_probe_vx.xxを実行すると、DDR帯域幅と利用率を監視および印刷します。

<!-- Source EN PDF p.95, block 1157 -->

一般的なプラットフォームの出力は次のとおりです。

<!-- Source EN PDF p.95, block 1158 -->

```text
V1.06_20200629
ddr freq: 928Mhz
CH0:
ddr monitor statistics:
ddr load = 3251.23MB/s(43.76%) [RD:1859.93MB/s(25.03%), WR:1391.30MB/s(18.72%), ACT(access :
active): 3.34, srex:0.54%, pdex:1.27%, clkstp:0.00%, lp:1.81%]
```

<!-- Source EN PDF p.95, block 1159 -->

RK3588の出力は次のようにします。

<!-- Source EN PDF p.96, block 1160 -->

```text
ddr freq: 2133Mhz
===========ALL=============CH0===============CH1==============CH2===============CH3========
LOAD: 4.51MB/s(0.03%), 1.23MB/s(0.04%), 1.13MB/s(0.03%), 1.16MB/s(0.04%),
 1.00MB/s(0.03%)
RD: 2.57MB/s(0.02%), 0.74MB/s(0.02%), 0.65MB/s(0.02%), 0.67MB/s(0.02%),
 0.51MB/s(0.02%)
WR: 1.94MB/s(0.01%), 0.49MB/s(0.02%), 0.48MB/s(0.01%), 0.49MB/s(0.02%),
 0.48MB/s(0.01%)
===========================================================================================
```

<!-- Source EN PDF p.96, block 1161 -->

統計の説明:

<!-- Source EN PDF p.96, block 1162 -->

| 出力 | 説明 |
|---|---|
| ALL | すべてのチャネルの合計帯域幅統計。 |
| CHx | DDR チャネル x の帯域幅統計。 |
| 記録された負荷(最高、分、vg) | ツールを実行している間、DDR バンク、最大、最小、平均帯域幅および負荷が記録されます。 |
| ロード/ロード | すべての DDR バンクの、このチャネルの帯域幅と負荷。 |
| RD | すべての DDR バンクの帯域幅と DDR 読み取りの割合。 |
| WR | すべての DDR バンクの帯域幅と DDR 書き込みの割合。 |
| PRE | DDR バンクの全てのバンクでは、コマンドの合計数から、プリチャージコマンドの割合が占められます。 ペアでプレチャージとアクティブコマンドが出現し、実際のハードウェア統計はなく、アクティブなコマンド統計結果は直接使用されます。 |
| ACT(アクセス:アクティブ) | DDR のすべてのバンクの場合、各 DDR アクティブコマンドの後に読み書きの平均数。 値が高いほど、DDRアドレスアクセスが連続して完了します。 |
| スレックス | DDR がセルフリフレッシュ状態にある時間の割合。 |
| pdex | DDR がパワーダウン状態にある時間の割合。 |
| clkstp | DDR がクロック停止状態にある時間の割合。 |
| srpdex | DDR がセルフリフレッシュ パワーダウン状態にある時間の割合。 |
| dsmex | DDR がディープ スリープ モード状態にある時間の割合。 |
| LP/低パワー | DDRが低い電力状態(低電力状態には、自己リフレッシュ、パワーダウン、クロックストップなど)にある時間の割合。 |

<!-- Source EN PDF p.97, block 1163 -->

### 5.7 よくある質問 {#57-faq}

<!-- Source EN PDF p.97, block 1164 -->

1）使用中に「/dev/mem」が存在しないという異常出力が発生した場合、出力は次のようになります。

<!-- Source EN PDF p.97, block 1165 -->

```text
rk3568:/ # rk-msch-probe_vx.xx -c rk356x
open /dev/mem error: No such file or directory
```

<!-- Source EN PDF p.97, block 1166 -->

このエラーは、CONFIG_DEVMEMオプションがカーネルの設定で無効になっているため、デバイスレジスタへのアクセスを防ぐことができます。

<!-- Source EN PDF p.97, block 1167 -->

ソリューション1:カーネルでは、CONFIG_DEVMEM=y を、android-11.config などの対応するコンフィグファイルに追加し、ファームウェアを再コンパイルします。

<!-- Source EN PDF p.97, block 1168 -->

解決策 2: カーネルで make menuconfig を実行し、 DEVMEM を検索して有効にし、カーネルを再コンパイルします (構成を上書きしないように注意してください)。

<!-- Source EN PDF p.97, block 1169 -->

```text
Symbol: DEVMEM [=y]
Type : bool
Prompt: /dev/mem virtual device support
Location:
    -> Device Drivers
(1) -> Character devices
  Defined at drivers/char/Kconfig:10
...
[*] /dev/mem virtual device support
...
```

<!-- Source EN PDF p.98, block 1170 -->

## 6. .. 第6章 RockchipDDR_UserTool(DDRはんだ付け検査ツール) ユーザーガイド {#6-chapter-6-rockchip-ddr_usertool-ddr-soldering-inspection-tool-user-guide}

<!-- Source EN PDF p.98, block 1171 -->

### 6.1 概要 {#61-overview}

<!-- Source EN PDF p.98, block 1172 -->

DDR_UserToolはDDRのはんだ付けする点検のための用具です。

<!-- Source EN PDF p.98, block 1173 -->

こちらのツールはhttps://redmine.rock-chips.com/documents/49, DDR相关资料_Verx.xx.7z->工具- >DDR_UserTool_vx.xx で公開されています。

<!-- Source EN PDF p.98, block 1174 -->

DDR_UserToolのバージョン番号は長い間変更されていないかもしれませんが、新しいプラットフォームをサポートする理由で内部設定ファイルは更新されることがあります。そのため、各新規プロジェクトではRedmineからDDR_UserToolの最新バージョンを入手する必要があります。

<!-- Source EN PDF p.98, block 1175 -->

### 6.2 テスト手順 {#62-testing-steps}

<!-- Source EN PDF p.98, block 1176 -->

#### 6.2.1 DDR_UserToolを英語バージョンに構成 {#621-configure-ddr_usertool-to-english-version}

<!-- Source EN PDF p.98, block 1177 -->

resource/config.iniを開き、"Selected=1"を"Selected=2"に変更して、言語を英語にセットします。

<!-- Source EN PDF p.98, block 1178 -->

![ソース技術図 - PDF 98](/docs/rockchip-ddr/assets/en-p98-figure1.webp)

<!-- Source EN PDF p.99, block 1179 -->

![ソース技術図 - PDF 99](/docs/rockchip-ddr/assets/en-p99-figure1.webp)

編集可能なスクリーンショットの転写 (元のフィールドと値):

```text
[Language]
Kinds=2
Selected=2
LangPath=Language\
Lang1File=Chinese.ini
Lang1FontName=宋体
Lang1FontSize=9
Lang1Tag=CHN
Lang1CHNTitle=中文
Lang1ENGTitle=Chinese
Lang2File=English.ini
Lang2FontName=Arial
Lang2FontSize=9
Lang2Tag=ENG
Lang2CHNTitle=英文
Lang2ENGTitle=English
[System]
```

<!-- Source EN PDF p.99, block 1180 -->

#### 6.2.2 DDR_UserTool.exe を開きます。 {#622-open-ddr_usertoolexe}

<!-- Source EN PDF p.99, block 1181 -->

注: Windows 7 の場合は、右クリックして [管理者として実行] を選択します。

<!-- Source EN PDF p.100, block 1182 -->

#### 6.2.3 テストファイルの選択 {#623-select-testfile}

<!-- Source EN PDF p.100, block 1183 -->

![ソース技術図 - PDF 100](/docs/rockchip-ddr/assets/en-p100-figure1.webp)

<!-- Source EN PDF p.100, block 1184 -->

TestFile は、ツール ディレクトリの下の「TestFile」フォルダにあり、ファイル拡張子は .cfg です。ターゲット プラットフォームと DDR 容量情報に基づいて、対応する TestFile を選択してください。

<!-- Source EN PDF p.100, block 1185 -->

注意してください:

<!-- Source EN PDF p.100, block 1186 -->

DDR4 x16 DDP (デュアル ダイ パッケージ) チップは 2 つの x8 チップとして扱う必要があります。例: 元々「4GB DDR4(1CS x 2pcs x 1Gb×16bit)」のマシンが DDR4 x16 DDP チップを使用している場合は、「4GB DDR4(1CS x 4pcs x 1Gb×8bit)」に対応する TestFile を選択する必要があります。 DDR4 x16 DDP チップの識別方法については、「DDR4 x16 DDP チップの識別方法」セクションを参照してください。

<!-- Source EN PDF p.100, block 1187 -->

LPDDR4とLPDDR4XのTestFilesは変更できません。

<!-- Source EN PDF p.100, block 1188 -->

DDR3L では、DDR3 に対応した TestFile を使用します。

<!-- Source EN PDF p.100, block 1189 -->

#### 6.2.4 テストファイルに署名する {#624-sign-testfile}

<!-- Source EN PDF p.100, block 1190 -->

この手順は、セキュアブート マシンにのみ適用されます。セキュアブートを持たないマシンでは、この手順をスキップします。

<!-- Source EN PDF p.101, block 1191 -->

![ソースコードのテクニカル図 — PDF 101](/docs/rockchip-ddr/assets/en-p101-figure1.webp)

<!-- Source EN PDF p.101, block 1192 -->

SecureBootTool で TestFile に署名して、セキュアブートマシンをテストします。 SecureBootTool は、次の機能も利用できます。 ht tps://redmine.rock-chips.com/documents/49。 チップ、キーなどの設定後、「Sign DDR File」をクリックして TestFile に署名します。 詳細は SecureBootTool_UserManual を参照してください。

<!-- Source EN PDF p.101, block 1193 -->

#### 6.2.5 ターゲットマシンをテスト状態にする {#625-put-the-target-machine-into-test-state}

<!-- Source EN PDF p.101, block 1194 -->

ターゲットマシンのOTGポートに接続します。可能であれば、シリアル ポートも接続することをお勧めします。

<!-- Source EN PDF p.101, block 1195 -->

ターゲット マシンをテスト状態にするには、いくつかの方法があります。

<!-- Source EN PDF p.101, block 1196 -->

ファームウェアがプログラムされていないマシン

<!-- Source EN PDF p.101, block 1197 -->

これらのマシンは本質的にマスククロム状態にあり、直接テストできます。

<!-- Source EN PDF p.101, block 1198 -->

マシンをマスククロム状態にする

<!-- Source EN PDF p.101, block 1199 -->

電源投入時にストレージデバイスの CLK と GND を短絡し、マシンをマスククロム状態にします。ショートする特定のピンについては、RK が公開している回路図を参照してください。通常、Maskrom モードに入るために予約されたボタンまたは TP があります。

<!-- Source EN PDF p.101, block 1200 -->

マシンをローダーモードにします

<!-- Source EN PDF p.101, block 1201 -->

ターゲット マシンがテスト状態になると、ツールには「1 つのデバイスが見つかりました」と表示されます。

<!-- Source EN PDF p.102, block 1202 -->

![ソース技術図 - PDF 102](/docs/rockchip-ddr/assets/en-p102-figure1.webp)

<!-- Source EN PDF p.102, block 1203 -->

#### 6.2.6 テストの開始 {#626-start-testing}

<!-- Source EN PDF p.102, block 1204 -->

![ソース技術図 - PDF 102](/docs/rockchip-ddr/assets/en-p102-figure2.webp)

<!-- Source EN PDF p.103, block 1205 -->

「テストの開始」をクリックします。進行状況バーがスクロールを開始し、テスト ログがツール インターフェイスに同期して表示されます。通常、テストが完了するまでに 2 分もかかりません。

<!-- Source EN PDF p.103, block 1206 -->

「AutoTest」を選択すると、デバイスの接続時にテストが自動的に実行されます。

<!-- Source EN PDF p.103, block 1207 -->

#### 6.2.7 テスト結果の取得 {#627-obtain-test-results}

<!-- Source EN PDF p.103, block 1208 -->

##### 6.2.7.1 テストパス {#6271-test-pass}

<!-- Source EN PDF p.103, block 1209 -->

![ソース技術図 — PDF 103](/docs/rockchip-ddr/assets/en-p103-figure1.webp)

<!-- Source EN PDF p.103, block 1210 -->

##### 6.2.7.2 テスト失敗 {#6272-test-fail}

<!-- Source EN PDF p.103, block 1211 -->

ツールによって出力されたエラー メッセージに基づいて、障害のある DDR チップと SoC を再はんだ付けします。特定の障害のある信号線を特定するには、「エラー メッセージと実際のハードウェア信号線の対応」のセクションを参照してください。

<!-- Source EN PDF p.103, block 1212 -->

テストに不合格となったマシンについては、修理後に再テストが必須であり、テストに合格するまで継続する必要があります。

<!-- Source EN PDF p.104, block 1213 -->

![ソースコードのテクニカル図 — PDF 104](/docs/rockchip-ddr/assets/en-p104-figure1.webp)

<!-- Source EN PDF p.104, block 1214 -->

##### 6.2.7.3 テストの中断 {#6273-test-interrupted}

<!-- Source EN PDF p.104, block 1215 -->

![ソースコードのテクニカル図 — PDF 104](/docs/rockchip-ddr/assets/en-p104-figure2.webp)

<!-- Source EN PDF p.105, block 1216 -->

トラブルシューティングについては、「テスト中断の理由」セクションを参照してください。

<!-- Source EN PDF p.105, block 1217 -->

### 6.3 よくある質問 {#63-faq}

<!-- Source EN PDF p.105, block 1218 -->

#### 6.3.1 DDR_UserToolテストDDRの安定性はできますか? {#631-can-ddr_usertool-test-ddr-stability}

<!-- Source EN PDF p.105, block 1219 -->

いいえ! DDR_UserToolは現在、DDRはんだ付け検査機能のみを提供します。 DDRの安定性テストについては、このドキュメントのセクション「DDR検証プロセス」を参照してください。

<!-- Source EN PDF p.105, block 1220 -->

#### 6.3.2 DDR_UserToolは、すべてのピンのはんだ付けの問題を検出できますか? {#632-can-ddr_usertool-detect-soldering-issues-for-all-pins}

<!-- Source EN PDF p.105, block 1221 -->

いいえ! DDR_UserToolはソフトウェアを通して速く、便利なDDRのはんだ付けする点検解決を提供しますが、ソフトウェアは制限があり、すべてのDDR関連のピンを検出できません、また他のモジュールのピンを検出できます。

<!-- Source EN PDF p.105, block 1222 -->

一般に、DDR DQ およびほとんどの CA ピンのはんだ付けの問題は検出できます。電源ピンおよび CKE、ODT ピンのはんだ付けの問題は検出できません。

<!-- Source EN PDF p.105, block 1223 -->

#### 6.3.3 DDR4 x16 DDPの破片を識別する方法 {#633-how-to-identify-ddr4-x16-ddp-chips}

<!-- Source EN PDF p.105, block 1224 -->

1\. 回路図を確認してください。 DDR4チップのM9ピンがSOC側のBG1ピンに接続されている場合は、x16 DDPチップです。 M9ピンがVSSに接続されている場合は、x16 DDPチップではありません。

<!-- Source EN PDF p.106, block 1225 -->

![ソースコードのテクニカル図 — PDF 106](/docs/rockchip-ddr/assets/en-p106-figure1.webp)

<!-- Source EN PDF p.106, block 1226 -->

2\。通常のマシン起動時のローダーログを確認してください。 DDR容量情報ログに「Die BW=8」と表示されていれば、x16 DDPチップが使用されていることを確認します。

<!-- Source EN PDF p.106, block 1227 -->

3\. チップデータシートを確認してください。 DDP(Dual Die Package)チップであることを示す明示的なステートメントを探します。 また、M9ピンがBG1の場合、x16 DDPチップです。 VSSの場合、それはそうではありません。

<!-- Source EN PDF p.106, block 1228 -->

#### 6.3.4 マシンの TestFile が見つかりません {#634-cannot-find-the-testfile-for-the-machine}

<!-- Source EN PDF p.106, block 1229 -->

アップデートを確認してください。

<!-- Source EN PDF p.106, block 1230 -->

新しいプラットフォームに対応する TestFile がまだない場合は、ツールの更新をお待ちください。

<!-- Source EN PDF p.106, block 1231 -->

TestFile をリリースしたプラットフォームの場合、通常、共通の DDR 容量情報に対応する TestFile があります。 TestFile は多数ありますので、よく確認してください。 DDR容量情報が特殊で該当するTestFileが見つからない場合はRedmine上で問い合わせてください。

<!-- Source EN PDF p.106, block 1232 -->

#### 6.3.5 テスト中断の理由 {#635-reasons-for-test-interruption}

<!-- Source EN PDF p.106, block 1233 -->

1 円 Windows 7で「管理者として実行」しない

<!-- Source EN PDF p.106, block 1234 -->

. . 誤った TestFile 選択 (例えば、プラットフォームの不一致、DDR タイプミスマッチ、DDR 容量情報不一致)

<!-- Source EN PDF p.107, block 1235 -->

3\. . マシンは、再入力テスト状態をし、繰り返しテストされた

<!-- Source EN PDF p.107, block 1236 -->

4 円 TestFile は、セキュアなブートマシンに署名されていない

<!-- Source EN PDF p.107, block 1237 -->

5 円 ツールとテストファイルを更新しない

<!-- Source EN PDF p.107, block 1238 -->

6 円 マシン電源の問題(USBの不足など)

<!-- Source EN PDF p.107, block 1239 -->

7\。 USB 接続の問題。ケーブルを交換するか、別のコンピューターを使用してテストしてみてください。

<!-- Source EN PDF p.107, block 1240 -->

8 円 マシンがローダーモードにある場合、テスト用のマスクモードを試す

<!-- Source EN PDF p.107, block 1241 -->

#### 6.3.6 エラーメッセージと実際のハードウェア信号線の対応 {#636-correspondence-between-error-messages-and-actual-hardware-signal-lines}

<!-- Source EN PDF p.107, block 1242 -->

CA バスの交換は許可されておらず、対応関係は一般に明確です。

<!-- Source EN PDF p.107, block 1243 -->

エラーメッセージにDQにエラーがある場合は、SoC側のピン名に対応します。ピン名の共通部分に注意してください。DDR タイプに対応する部分ではありません。たとえば、次の図は RK3528 DDR4 回路図の一部であり、ピン名の共通部分が緑色のボックスで強調表示されています。ツールが DQ1_B エラーを報告する場合、SoC 上の DDRPHY_B_DQ1 ピンに対応する信号ライン (DDR4_DQU0_B 信号ライン) に問題があることを意味します。

<!-- Source EN PDF p.108, block 1244 -->

![ソースコードのテクニカル図 — PDF 108](/docs/rockchip-ddr/assets/en-p108-figure1.webp)

<!-- Source EN PDF p.108, block 1245 -->

#### 6.3.7 DDR_UserToolテスト FAIL, しかし、X線はははんだ付けの問題を示しません {#637-ddr_usertool-test-fail-but-x-ray-shows-no-soldering-issues}

<!-- Source EN PDF p.108, block 1246 -->

X 線では、はんだ付けの問題がすべて検出できるわけではありません。 DDR チップと SoC を再はんだ付けしてみることをお勧めします。

<!-- Source EN PDF p.109, block 1247 -->

#### 6.3.8 再はんだ付けしてもテストに失敗する {#638-re-soldered-but-still-test-fail}

<!-- Source EN PDF p.109, block 1248 -->

1 円 TestFile の不適切な選択、またはツールおよび TestFile が更新されていない

<!-- Source EN PDF p.109, block 1249 -->

. . DDRチップ面とSoC面の両面に冷間は、再ソーダ部が必要

<!-- Source EN PDF p.109, block 1250 -->

3\. . 非導電性トレースなどのPCBプロセスの問題

<!-- Source EN PDF p.109, block 1251 -->

4 円 その他非DDR-ソーダの問題(DDRチップの問題、ハードウェア設計の問題、電源の問題など)

<!-- Source EN PDF p.109, block 1252 -->

#### 6.3.9 多数のマシンのテストが失敗する {#639-large-number-of-machines-test-fail}

<!-- Source EN PDF p.109, block 1253 -->

1 円 TestFile の不適切な選択、またはツールおよび TestFile が更新されていない

<!-- Source EN PDF p.109, block 1254 -->

. . 組立工場やPCB工程の問題

<!-- Source EN PDF p.109, block 1255 -->

3\. . その他非DDR-ソーダの問題(DDRチップの問題、ハードウェア設計の問題、電源の問題など)

<!-- Source EN PDF p.109, block 1256 -->

#### 6.3.10 Redmine に関してさらに質問する必要がある {#6310-further-questions-need-to-be-asked-on-redmine}

<!-- Source EN PDF p.109, block 1257 -->

コミュニケーション効率を向上させるために、問題を明確に説明することに加えて、次の情報を提供してください。

<!-- Source EN PDF p.109, block 1258 -->

1 円 DDR PNとデータシート

<!-- Source EN PDF p.109, block 1259 -->

. . 基板上に搭載されているDDRチップの数、回路図で優先的に

<!-- Source EN PDF p.109, block 1260 -->

3\. . 使用されるTestFile

<!-- Source EN PDF p.109, block 1261 -->

4 円 異常機械のプロポーション

<!-- Source EN PDF p.109, block 1262 -->

5\. ツールディレクトリの下の DDR_Test_Log.txt, リソースのログファイルに対応, テスト中にシリアルポートログ (通常のマシンがある場合, 解析のための通常の機械からこれらのログを提供してください)

<!-- Source EN PDF p.109, block 1263 -->

6 円 電源オン(通常の機械がある場合、解析のための通常の機械からの電源オンのログも提供してください)中にシリアルポートログ

<!-- Source EN PDF p.110, block 1264 -->

## 7. . Chapter-7 Rockchip開発者ガイド HAL DDR ECC {#7-chapter-7-rockchip-developer-guide-hal-ddr-ecc}

<!-- Source EN PDF p.110, block 1265 -->

### 7.1 適用性 {#71-applicability}

<!-- Source EN PDF p.110, block 1266 -->

このドキュメントは HAL を備えたシステムにのみ適用され、Linux システムには適用されません。

<!-- Source EN PDF p.110, block 1267 -->

### 7.2 用語の説明 {#72-terminology-explanation}

<!-- Source EN PDF p.110, block 1268 -->

| 略語 | 説明 |
|---|---|
| ECC | エラー修正コード |
| SEC ECC | シングルビットシングルエラー訂正コード |
| DED ECC | 二重誤り検出誤り訂正符号 |
| DDR | ダブルデータレートSDRAM |
| CE | 修正可能なエラー |
| UE | 修正不可能なエラー |
| cs | チップセレクト |
| 行 | DDR 行アドレスを指します |
| チップID | DDR チップ ID を指します。現在アクティブ化されていません。無視してください。 |
| 銀行グループ | DDR4バンクグループアドレスを参照し、他のDDRタイプでは無視します |
| バンク | DDRバンクアドレスを参照します |
| コル | DDR列アドレスを参照します |
| ビット位置 | CEにより補正されたビット位置を指します。 |

<!-- Source EN PDF p.110, block 1269 -->

### 7.3 はじめに {#73-introduction}

<!-- Source EN PDF p.110, block 1270 -->

ECC は、DDR ECC が DDR データの誤検出と修正のために利用されている間、エラー修正コードの略です。 RK3568 は、DDR のデータチャネルと一緒に ECC データを保存するための専用の DDR チャネルを追加する SideBand ECC をサポートしています。 ECC は 1 ビットのエラーを修正し、2 ビットのエラーを検出する機能を備えています。

<!-- Source EN PDF p.111, block 1271 -->

### 7.4 DDR ECC を有効にする {#74-enable-ddr-ecc}

<!-- Source EN PDF p.111, block 1272 -->

1\. ECCを有効にします: チップがDDR_ECC_DQ0-7に取り付けられたときに、DDR ECCは自動的に有効になります。

<!-- Source EN PDF p.111, block 1273 -->

2\. DDR_ECC_DQ0-7の機能: ECCは32ビットDQデータ+ 7ビットECCデータを使用します。 DDR_ECC_DQ0-7は、DQ0-DQ31から計算されたECCデータを格納します。 それゆえ、追加のチップはECCデータを保存する必要があります。

<!-- Source EN PDF p.111, block 1274 -->

3\. 追加ECCチップの要件:追加のECCチップは、DQ0-31に取り付けられたチップの種類、列、列、およびバンクと一致しなければなりません。

<!-- Source EN PDF p.111, block 1275 -->

4\。サポートされている DDR タイプ: すべての DDR タイプが ECC をサポートしています。

<!-- Source EN PDF p.111, block 1276 -->

### 7.5 HAL での DDR ECC 情報の取得 {#75-getting-ddr-ecc-information-in-hal}

<!-- Source EN PDF p.111, block 1277 -->

DDR ECC の特定のエラー チェックおよび訂正動作は、IP 設計によって実現されます。ソフトウェアは関連情報を取得できます。

<!-- Source EN PDF p.111, block 1278 -->

#### 7.5.1 設定 {#751-configuration}

<!-- Source EN PDF p.111, block 1279 -->

プロジェクトの hal_conf.h ファイルで、DDR ECC モジュールを有効にします。たとえば、rk3568の場合、 project/rk3568/src/hal_conf.h に次のコードを追加します。

<!-- Source EN PDF p.111, block 1280 -->

```text
#define HAL_DDR_ECC_MODULE_ENABLED
```

<!-- Source EN PDF p.111, block 1281 -->

#### 7.5.2 コードと API {#752-code-and-api}

<!-- Source EN PDF p.111, block 1282 -->

```text
lib/hal/src/hal_ddr_ecc.c
```

<!-- Source EN PDF p.111, block 1283 -->

```text
lib/hal/inc/hal_ddr_ecc.h
```

<!-- Source EN PDF p.111, block 1284 -->

```text
/* Initialize DDR ECC related information */
HAL_Status HAL_DDR_ECC_Init(struct DDR_ECC_CNT *p);
/*
 * Get cumulative statistical information of DDR ECC, including the number of single-bit
 * correctable errors and double-bit detectable but uncorrectable errors
 */
HAL_Status HAL_DDR_ECC_GetInfo(struct DDR_ECC_CNT *p);
```

<!-- Source EN PDF p.111, block 1285 -->

#### 7.5.3 使用例 {#753-example-usage}

<!-- Source EN PDF p.111, block 1286 -->

上位層のソフトウェアは、ソフトウェア ポーリングとハードウェア割り込みの 2 つの方法を通じて DDR ECC 情報を取得できます。

<!-- Source EN PDF p.111, block 1287 -->

ソフトウェアポーリング方式

<!-- Source EN PDF p.112, block 1288 -->

例:

<!-- Source EN PDF p.112, block 1289 -->

```text
struct DDR_ECC_CNT eccInfo;
void HAL_DDR_ECC_TEST_POLL(void)
{
    uint32_t cpuID;
    cpuID = HAL_CPU_TOPOLOGY_GetCurrentCpuId();
    if (cpuID == 0) { /* Use a CPU, thread, or other method to
initialize and poll DDR ECC status */
        HAL_DDR_ECC_Init(&eccInfo);
        while (1) { /* After initializing DDR ECC information,
poll to get DDR ECC information */
            HAL_DDR_ECC_GetInfo(&eccInfo); /* Cumulative CE and UE counts are stored
in the eccInfo structure */
            HAL_DelayMs(50);/* Polling interval, or other APIs to let the CPU idle */
        }
    }
}
```

<!-- Source EN PDF p.112, block 1290 -->

ハードウェア割り込み方式

<!-- Source EN PDF p.112, block 1291 -->

例:

<!-- Source EN PDF p.112, block 1292 -->

```text
struct DDR_ECC_CNT eccInfo;
void HAL_DDR_ECC_IRQHandler(uint32_t irq)
{
    HAL_DDR_ECC_GetInfo(&eccInfo);
}
void HAL_DDR_ECC_TEST_INT(void)
{
    uint32_t cpuID;
    cpuID = HAL_CPU_TOPOLOGY_GetCurrentCpuId();
    if (cpuID == 0) { /* Use a CPU, thread, or other method to initialize DDR ECC
related */
        HAL_DDR_ECC_Init(&eccInfo);
        HAL_GIC_SetHandler(DDR_ECC_CE_IRQn, HAL_DDR_ECC_IRQHandler); /* Attach CE
interrupt service routine */
        HAL_GIC_SetHandler(DDR_ECC_UE_IRQn, HAL_DDR_ECC_IRQHandler); /* Attach UE
interrupt service routine */
        HAL_GIC_Enable(DDR_ECC_CE_IRQn); /* Enable CE interrupt
service */
        HAL_GIC_Enable(DDR_ECC_UE_IRQn); /* Enable UE interrupt
service */
    }
}
```

<!-- Source EN PDF p.112, block 1293 -->

ECCエラーが検出された場合は、取得したECC情報を印刷します。

<!-- Source EN PDF p.113, block 1294 -->

```text
# 2 CE (correctable errors) detected
[HAL WARNING] DDR ECC error: CE, 2 errors, the last is in DDR cs 0, Row 0xa0, ChipID
0x0, BankGroup 0x0, Bank 0x5, Col 0x318, Bit position 0x10000000
# 1 UE (uncorrectable error) detected
[HAL ERROR] DDR ECC error: UE, 1 errors, the last is in DDR cs 0, Row 0xa0, ChipID
0x0, bankGroup 0x0, Bank 0x5, Col 0x354
```

<!-- Source EN PDF p.113, block 1295 -->

### 7.6 DDR ECC データポイズン {#76-ddr-ecc-data-poison}

<!-- Source EN PDF p.113, block 1296 -->

DDR ECC の機能を検証する方法があります。 DDR ECC データ ポイズニングが有効になると、特定の物理アドレスへの書き込みと読み取りによって DDR ECC CE/UE がトリガーされます。

<!-- Source EN PDF p.113, block 1297 -->

#### 7.6.1 コードと API {#761-code-and-api}

<!-- Source EN PDF p.113, block 1298 -->

```text
lib/hal/src/hal_ddr_ecc.c
```

<!-- Source EN PDF p.113, block 1299 -->

```text
lib/hal/inc/hal_ddr_ecc.h
```

<!-- Source EN PDF p.113, block 1300 -->

```text
/* Enable DDR ECC error injection */
HAL_Status HAL_DDR_ECC_PoisonEnable(struct DDR_ECC_CNT *p);
/* Disable DDR ECC error injection */
HAL_Status HAL_DDR_ECC_PoisonDisable(struct DDR_ECC_CNT *p);
```

<!-- Source EN PDF p.113, block 1301 -->

デフォルトでは、DDR ECCのデータ毒は単一ビット検出可能で、正しいエラー(CE)です。 変更する

<!-- Source EN PDF p.113, block 1302 -->

ダブルビットの検出可能だが訂正不可能なエラー (UE) は、次のように変更します。

<!-- Source EN PDF p.113, block 1303 -->

```text
static HAL_Status DDR_ECC_SMCPoison(uint32_t eccPoisonEn,
                                    struct DDR_ECC_CNT *priv)
{
    ...
    pShareMemCfg->eccPoisonMode = DDR_ECC_UE_DATA_POISON;
    ...
}
```

<!-- Source EN PDF p.113, block 1304 -->

#### 7.6.2 使用例 {#762-example-usage}

<!-- Source EN PDF p.113, block 1305 -->

```text
struct DDR_ECC_CNT eccInfo;
void DDR_ECC_PoisonTriger(struct DDR_ECC_CNT *priv)
{
    uint32_t volatile *p = NULL;
    printf("DDR_ECC debug: eccPoisonAddr = 0x%llx\n", priv->eccPoisonAddr);
    if (priv->eccPoisonAddr) {
        p = (uint32_t volatile *)priv->eccPoisonAddr;
        *p = 0x5aa5f00f; /* Write to the DDR ECC data poison physical address */
        HAL_DCACHE_CleanInvalidate(); /* If the address attribute is cacheable, flush Dcache
to ensure the write is successful */
        printf("DDR_ECC debug: %p = 0x%x, reread = 0x%x\n", p, *p, *p);
    }
}
void DDR_ECC_GetInfo(void)
{
    HAL_DDR_ECC_GetInfo(&eccInfo);
}
void HAL_DDR_ECC_TEST_POLL(void)
{
    uint32_t cpuID;
    uint32_t i = 10;
    cpuID = HAL_CPU_TOPOLOGY_GetCurrentCpuId();
    if (cpuID == 0) {
        HAL_DDR_ECC_Init(&eccInfo);
        HAL_DDR_ECC_PoisonEnable(&eccInfo);/* Enable DDR ECC data poison, the physical
address for data poison will be saved in eccInfo.eccPoisonAddr */
        while (i) {
            DDR_ECC_GetInfo();
            HAL_DelayMs(50);
            i--;
            if (i == 5) {
                DDR_ECC_PoisonTriger(&eccInfo); /* Trigger DDR ECC error */
            }
        }
        HAL_DDR_ECC_PoisonDisable(&eccInfo);
    }
}
```

<!-- Source EN PDF p.114, block 1307 -->

### 7.7 注意事項 {#77-notes}

<!-- Source EN PDF p.114, block 1308 -->

1\。 DDR ECC は DDR 空間 [0x100000、0x1F0000] を利用します。この空間が MMU にマッピングされていない場合は、マッピングを追加する必要があります。

<!-- Source EN PDF p.114, block 1309 -->

```text
--- a/lib/CMSIS/Device/RK3568/Source/Templates/mmu_rk3568.c
+++ b/lib/CMSIS/Device/RK3568/Source/Templates/mmu_rk3568.c
@@ -41,6 +41,8 @@ void MMU_CreateTranslationTable(void)
     // Define dram address space
    ...
+ MMU_TTSection(MMUTable, 0x100000, 0x100000 >> 20, Sect_Normal);
    ...
```

<!-- Source EN PDF p.114, block 1310 -->

2\。データポイズンの物理アドレス空間が HAL にマッピングされていない可能性があるため、マッピングを追加する必要があります。たとえば、アドレスが 0x13576c20 の場合、次の変更を追加します。

<!-- Source EN PDF p.115, block 1311 -->

```text
--- a/lib/CMSIS/Device/RK3568/Source/Templates/mmu_rk3568.c
+++ b/lib/CMSIS/Device/RK3568/Source/Templates/mmu_rk3568.c
@@ -41,6 +41,8 @@ void MMU_CreateTranslationTable(void)
     // Define dram address space
    ...
+ MMU_TTSection(MMUTable, 0x13500000, 0x100000 >> 20, Sect_Normal);
    ...
```

<!-- Source EN PDF p.115, block 1312 -->

3\。 DED ECC は CPU データ中止例外をトリガーします。 HAL はデフォルトでは対応していないため、DDR ECC UE のエラー印刷を印刷したい場合は、以下の修正を追加してください。

<!-- Source EN PDF p.115, block 1313 -->

```text
--- a/lib/CMSIS/Device/RK3568/Source/Templates/GCC/startup_rk3568.c
+++ b/lib/CMSIS/Device/RK3568/Source/Templates/GCC/startup_rk3568.c
@@ -237,6 +237,7 @@ void Reset_Handler(void)
  *----------------------------------------------------------------------------*/
 void Default_Handler(void)
 {
+ DDR_ECC_GetInfo();
     while(1);
 }
```

{% endraw %}
