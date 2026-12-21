---
title: 完全なRockchipストレージFAQ:プログラミング、UBIFS、EMMC、NAND、SPI NOR、高速ブート
description: 完全なRockchipストレージFAQ:プログラミング、UBIFS、EMMC、NAND、SPI NORおよび高速ブート — RK-PC-YF-133 V2.2.0; MTD、FTL、CONT_READ、AUTO_MERGE。
translation_key: 101-rockchip-storage-faq
slug: 101-rockchip-storage-faq
lang: ja
date: '2026-10-23'
author: ArmSoM 編集部 · Rockchip 資料に基づく
category: storage
products: []
tags:
- ArmSoM
- Rockchip
- ストレージ
- UBIFS
- EMMC
- SPI NAND
- SPI NOR
excerpt: 完全なRockchipストレージFAQ:プログラミング、UBIFS、EMMC、NAND、SPI NORおよび高速ブート — RK-PC-YF-133 V2.2.0; MTD、FTL、CONT_READ、AUTO_MERGE。
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

# 完全なRockchipストレージFAQ:プログラミング、UBIFS、EMMC、NAND、SPI NOR、高速ブート

この記事では、中国RK-PC-YF-133 / V2.2.0 PDF(ページ6〜55):すべての10章、質問と回答、ログ、コマンド、パラメータ、テーブル、パッチおよび数字を保存します。 英語での対応は行いません。 英語、ロシア語、ドイツ語は中国語を完全に翻訳します。4つの使用は、ローカライズされたキャプションと元の中国数字、英語の画像を浄化しません。 ソースは、カーネルバージョンのない「すべての製品」をリストします。例は複数のSoC、SDK、カーネルブランチに分類されます。 ArmSoMボードの全てのサポートは確立しません。 プラットフォーム参照としてこの使用してください:ボードのSoC、フラッシュ/EMMCモデルとパワー/ I / O、SDK / BSP、ローダー、U-ボット、カーネル、MTD / rkflash / rknandフレームワークおよびパーティションを確認します。 ベンダー/カスタムテスト、レート、耐久性の数値はすべてソース例です。ArmSoMハードウェアの検証は行われていません。

> 安全:例には、デバイス全体の消去、ubiformat、プログラミング、再配置、ハードウェアピンの不足とタイミングの加速が含まれます。 それらは、不可逆のデータ/アイデンティティの損失、ブート障害およびハードウェアリスクを引き起こす可能性があります。 生産装置に直接実行しないでください。 最初にバックアップして、回路図/BSPを検証してください。 このページはコマンドを実行しません。 ソースの曖昧さ、§2.13 TEST02の「ubifsは整合性チェックがない」、2つのEXT CSDフィールドがTYPE_B、§4.5はオープンスタイルフラグで開き、矛盾した見出し/パスは推測されるのではなく保存され、文書化されます。

[ArmSoM Docs](https://docs.armsom.org/)・[RockchipLinuxカーネル](https://github.com/rockchip-linux/kernel)・[EDITORIAL-NOTES](/docs/rockchip-storage-faq/EDITORIAL-NOTES.md)

<!-- Chinese PDF p.6 -->

## 1. . ファームウェアのプログラミングの問題 {#1-firmware-programming-issues}

<!-- Chinese PDF p.6 -->

### 1.1 プログラミング中のローダーの役割 {#11-role-of-loader-during-programming}

<!-- Chinese PDF p.6 -->

![1.1 プログラミング中のローダーの役割:中国オリジナル図、ページ6](/docs/rockchip-storage-faq/assets/cn-p006-figure-01.webp)

*1.1 プログラミング中のローダーの役割:中国オリジナル図、ページ6*

<!-- Chinese PDF p.6 -->

### 1.2 フラッシュツールエラー {#12-flash-tool-errors}

<!-- Chinese PDF p.6 -->

ツールインターフェイス:

<!-- Chinese PDF p.6 -->

![1.2 フラッシュツールエラー:中国オリジナル図、ページ 6](/docs/rockchip-storage-faq/assets/cn-p006-figure-02.webp)

※1.2 フラッシュツールエラー:中国オリジナルフィギュア、ページ6*

<!-- Chinese PDF p.6 -->

ツールログ:

<!-- Chinese PDF p.6 -->

```text
18:05:40 125    Layer<1-1-2-3-1>:下载Boot成功
18:05:40 127    Layer<1-1-2-3-1>:等待Maskrom开始
18:05:40 552    Layer<1-1-2-3-1>:等待Maskrom成功
18:05:40 557    Layer<1-1-2-3-1>:测试设备开始
18:05:40 572    Layer<1-1-2-3-1>:测试设备成功
18:05:40 583    Layer<1-1-2-3-1>:校验芯⽚开始
18:05:40 592    Layer<1-1-2-3-1>:校验芯⽚成功
18:05:40 600    Layer<1-1-2-3-1>:获取FlashInfo开始
18:05:40 606    <LAYER 1-12-3-1> INFO:FlashInfo: 00 00 00 00 00 04 04 00 28 00 00
18:05:40 615    <LAYER 1-12-3-1> INFO:GetFlashInfo-->Emmc storage.
18:05:40 626    Layer<1-1-2-3-1>:获取FlashInfo成功
18:05:40 640    Layer<1-1-2-3-1>:准备IDB开始
18:05:40 645    <LAYER 1-12-3-1> ERROR:PrepareIDB-->No Found 1st Flash CS
18:05:40 663    Error:Layer<1-1-2-3-1>:准备IDB失败
18:05:40 686    Layer<1-12-3-1>: RunProc is ending, ret=0
```

<!-- Chinese PDF p.7 -->

装置 UART の出力:

<!-- Chinese PDF p.7 -->

```text
ddr.bin log:     DDR Version V1.30 20191125
ddr.bin log:     REG2C: 0x00000031, 0x00000031
ddr.bin log:     In
ddr.bin log:     451MHz
ddr.bin log:     DDR2
ddr.bin log:     Col=10 Bank=2 Row=13 Size=64MB
ddr.bin log:     msch:0
ddr.bin log:     OUT
usbplug log:     Boot1 Release Time: Dec  7 2020 11:25:17, version: 1.25
usbplug log:     chip_id:000000,0
usbplug log:     DPLL = 1300 MHz
usbplug log:     ...nandc_flash_init enter...
usbplug log:     No.1 FLASH ID:ff ff ff ff ff ff                          /* flash id 全 FF，未探测到 SLC Nand */
usbplug log:     DPLL = 1300 MHz
usbplug log:     sfc nor id: ff ff ff                                     /* flash id 全 FF，未探测到 SPI Nor */
usbplug log:     DPLL = 1300 MHz
usbplug log:     sfc_nand id: ff ff ff                                    /* flash id 全 FF，未探测到 SPI Nand */
usbplug log:     UsbBoot ...11943
usbplug log:     powerOn 664713
```

<!-- Chinese PDF p.7 -->

分析:

<!-- Chinese PDF p.7 -->

**1.** ddr.binのログが異常な場合は、DDRエンジニアに相談してください。

<!-- Chinese PDF p.7 -->

**2.** 並列SLC NAND、SPI NANDまたはSPI NORの場合、アップグレード中にすべてのFFフラッシュIDは通常、異常フラッシュVCC、I/O電圧またははんだ付けを示します。

<!-- Chinese PDF p.7 -->

**3.** フラッシュIDが正しいが「まだサポートされていないデバイス!」とRK SpiNorとSLC Nand SupportListがプラットフォームのサポートをリストすると、ファームウェアは古いため、このデバイスサポートが欠如します。 ストレージドライバを最初に更新してください: Redmine → FAE プロジェクト → Documents → Nand Flash サポートリスト → ストレージパッチリンク。

<!-- Chinese PDF p.7 -->

**4.** 更新後にダウンロードが失敗した場合は、RKストレージエンジニアに相談してください。

<!-- Chinese PDF p.7 -->

### 1.3 SLC NANDイメージは起動しません {#13-slc-nand-image-does-not-boot}

<!-- Chinese PDF p.8 -->

#### 1.3.1 pin38 機能が有効 {#131-pin38-function-is-enabled}

<!-- Chinese PDF p.8 -->

典型的なプログラミングのログ:

<!-- Chinese PDF p.8 -->

```text
prog read s error: = 7fc00 1fff0e0 ffffffff
prog read d error: = 7fc00 0 ffffffff
phyBlk = 0x1ff die = 0 block_in_die = 0x1ff 0x80000000
prog read s error: = 7f800 1fef0e0 ffffffff
prog read d error: = 7f800 0 ffffffff
phyBlk = 0x1fe die = 0 block_in_die = 0x1fe 0xc0000000
prog read s error: = 7f400 1fdf0e0 ffffffff
prog read d error: = 7f400 0 ffffffff
```

<!-- Chinese PDF p.8 -->

フラッシュピン38の機能があるかどうかを確認し、無効にするレベルで保持されます。

- lock#: 通常の内部プルアップで動作する。 外部プルアップを解除または追加する。
- PT: 通常の内部プルダウンで高機能。 外部プルダウンを解除または追加します。
- NC:機能なし、接続解除を解除します。

<!-- Chinese PDF p.8 -->

### 1.4 SPI NANDブートはSPLで固定します {#14-spi-nand-boot-stalls-at-spl}

<!-- Chinese PDF p.8 -->

以下のログは、SDKがSPI NANDデバイス用のソフトウェアサポートが不足していることを示しています。 対応するストレージパッチをRedmine → FAE プロジェクト → Documents → Nandフラッシュサポートリストで入手してください。

<!-- Chinese PDF p.8 -->

```text
DDR Version V1.04 20201030
DDR, 328MHz
BW=32 Col=10 Bk=8 CS0 Row=15 CS=1 Die BW=16 Size=1024MB
change to 328MHz
change to 528MHz
change to 784MHz
change to 924MHz(final freq)
out
U-Boot SPL board init
U-Boot SPL 2017.09.g2d25c32e07-201118 #huke (Feb 26 2021 - 13:51:03)
unknown raw ID phN    # 该 log 说明 spl 驱动未⽀持该颗粒，需重新编译 spl，且核对并更新 uboot, kernel 对
应补丁
unrecognized JEDEC id bytes: ff, 98, ed
Tring to boot from MMC1
Card did not respond to voltage select!
mmc_init: -95, time 9
spl: mmc init failed with error: -95
SPL: failed to boot from all boot devices
### ERROR ### Please RESET the board ###
# Reset the board to bootrom #
```

<!-- Chinese PDF p.8 -->

### 1.5 マスクモードの入力 {#15-entering-maskrom-mode}

<!-- Chinese PDF p.8 -->

**1.** マスクボタン:リセット、マスクローム、リリースリセット(ツールはマスクロームを表示する必要があります)を保持し、マスクロームを解放します。異常な動作を避けるために注文事項。

<!-- Chinese PDF p.8 -->

**2.** マスクボタンがなければ、ソースは、フラッシュデータラインio0を地面に短くすることによってそのボタンを置き換えます。 これは、ソース手順、ボードに依存しない配線命令ではありません。 任意のハードウェア操作の前に実際の回路図を確認してください。

<!-- Chinese PDF p.9 -->

### 1.6 別々にSPLを造るテスト {#16-building-and-testing-spl-separately}

<!-- Chinese PDF p.9 -->

ビルド方法を変更します。SDK は、あらかじめビルドした SPL ファームウェアを rkbin/bin/xx/ から使用しています。そのため、./build.sh u-boot によって生成された loader は、SPL をコンパイルするだけではパッケージ化しません。以下のコマンドを使用して、SPL をパッケージ化してください。

<!-- Chinese PDF p.9 -->

```text
cd uboot
./make.sh rv1126
./make.sh spl-s
```

<!-- Chinese PDF p.9 -->

uboot の出力: rv1126_spl_loader_vxxx.xxx.bin および uboot.img。 この loader.bin および uboot.img を使用して下さい。

ログを使用してSPLの更新を確認します。例えば、「U-Boot SPL 2017.09-gf899931b5f-201209 #ldq (Dec 10 2020 - 15:34:13)」です。コンパイルされたバージョンを識別することを確認してください。

SDK SPL を交換するには、コンパイルした uboot/spl/u-boot-spl.bin を ./rkbin/bin/xx/xxxx_spl_xxxx.bin にコピーします。

<!-- Chinese PDF p.9 -->

### 1.7 フラッシュ画像の取得とデバッグ情報の取得 {#17-obtaining-flash-images-and-debug-information}

<!-- Chinese PDF p.9 -->

#### 1.7.1 輸出イメージ {#171-export-image}

<!-- Chinese PDF p.9 -->

アンドロイドツール: マスクロームモードでファームウェアをエクスポートします。

<!-- Chinese PDF p.9 -->

![1.7.1 輸出イメージ:中国元の図、ページ9](/docs/rockchip-storage-faq/assets/cn-p009-figure-01.webp)

*1.7.1 輸出イメージ:中国原図、9ページ*

<!-- Chinese PDF p.9 -->

ロード機モードでエクスポート:ローダーのダウンロードは必要ありません。 画像をエクスポートするためのツールでアドレスを直接入力します。

Linux のアップグレードツール & Android_Console_Tool: マスクモードのエクスポート:

<!-- Chinese PDF p.10 -->

```text
db MiniloadAll.bin
rl 0x0 0x10000 Exportimage.bin
```

<!-- Chinese PDF p.10 -->

積込み機モードの輸出:

<!-- Chinese PDF p.10 -->

```text
rl 0x0 0x10000 Exportimage.bin
```

<!-- Chinese PDF p.10 -->

注意:セクターは、業界ごとに512Bを使用する。

ツールキット:

<!-- Chinese PDF p.10 -->

![1.7.1 輸出イメージ:中国元の図、10ページ](/assets/localized/figures/en/3007267b7d3b037cd7ae.webp)

*1.7.1 輸出イメージ:中国原図、10ページ*

<!-- Chinese PDF p.10 -->

#### 1.7.2 ダンプ すべて {#172-dump-all}

<!-- Chinese PDF p.10 -->

dump_all.bin で終わる特別な積込み機は RK FTL に特定されたフラッシュ情報を渡します。

<!-- Chinese PDF p.11 -->

![1.7.2 ダンプ すべて: 中国オリジナルフィギュア、ページ 11](/docs/rockchip-storage-faq/assets/cn-p011-figure-01.webp)

*1.7.2 ダンプ 全て:中国オリジナルフィギュア、ページ 11*

<!-- Chinese PDF p.11 -->

#### 1.7.3 フラッシュストレステスト {#173-flash-stress-test}

<!-- Chinese PDF p.11 -->

stress_test.binで終わる特別な積込み機は基本的なフラッシュ読まれた/writeeraseの圧力テストを実行します。

<!-- Chinese PDF p.11 -->

![1.7.3 フラッシュストレステスト:中国オリジナルフィギュア、ページ11](/docs/rockchip-storage-faq/assets/cn-p011-figure-02.webp)

*1.7.3 フラッシュストレステスト:中国オリジナルフィギュア、ページ11*

<!-- Chinese PDF p.11 -->

#### 1.7.4 フラッシュ消去 すべて {#174-flash-erase-all}

<!-- Chinese PDF p.11 -->

erase_all.binで終わる特別な積込み機はすべてのフラッシュデータを消去します。

<!-- Chinese PDF p.12 -->

![1.7.4 フラッシュ消去 すべて: 中国オリジナル図, ページ 12](/docs/rockchip-storage-faq/assets/cn-p012-figure-01.webp)

※1.7.4 フラッシュ消去 中国語オリジナル図・ページ12*

<!-- Chinese PDF p.12 -->

## 2. . ファイルシステムの問題 {#2-filesystem-issues}

<!-- Chinese PDF p.12 -->

### 2.1 UBIFSパーティションはアップグレード前に完全に消去されません {#21-ubifs-partition-not-fully-erased-before-upgrade}

<!-- Chinese PDF p.12 -->

UBIFSを使用してイメージをアップグレードする前に、ターゲットパーティション全体を削除したり、ubiupdatevolを使って更新したりします。 典型的な間違い:

<!-- Chinese PDF p.12 -->

```text
...
[    4.452318] ubi0: attaching mtd5
[    4.685258] ubi0 error: ubi_attach: bad image sequence number 1251817256 in PEB 543, expected
1051610977
[    4.685317] Erase counter header dump:
[    4.685334]  magic          0x55424923
[    4.685348]  version        1
[    4.685361]  ec             1
[    4.685374]  vid_hdr_offset 2048
[    4.685386]  data_offset    4096
[    4.685400]  image_seq      1251817256
[    4.685413]  hdr_crc        0x88225c8a
[    4.685426] erase counter header hexdump:
[    4.685753] ubi0 error: ubi_attach_mtd_dev: failed to attach mtd5, error -22
[    4.685814] UBI error: cannot attach mtd5
...
[    4.695772] ALSA device list:
[    4.695796]   #7: Loopback 1
[    4.696063] VFS: Cannot open root device "ubi0:rootfs" or unknown-block(0,0): error -19
[    4.696091] Please append a correct "root=" boot option; here are the available partitions:
...
```

<!-- Chinese PDF p.12 -->

推奨ツールバージョン:

<!-- Chinese PDF p.13 -->

Windows rkdevtool v2.79以降、Linux_Upgrade_Tool_v1.59以降。

<!-- Chinese PDF p.13 -->

### 2.2 UBIFSイメージはフラッシュジオメトリに一致しません {#22-ubifs-image-does-not-match-flash-geometry}

<!-- Chinese PDF p.13 -->

-e や -m などのフラッシュ関連の mkfs オプションが実際のデバイスにマッチしていることを確認します。 それ以外の場合、起動されたシステムが UBI 情報を見つけることができません。 典型的なエラー — ケース 1:

<!-- Chinese PDF p.13 -->

```text
...
[    1.319729] ubi0: attaching mtd3
[    1.549286] ubi0: scanning is finished
[    1.549326] ubi0 error: ubi_read_volume_table: the layout volume was not found
[    1.549464] ubi0 error: ubi_attach_mtd_dev: failed to attach mtd3, error -22
[    1.549499] UBI error: cannot attach mtd3
...
[    1.563848]   #7: Loopback 1
[    1.564173] UBIFS error (pid: 1): cannot open "ubi0:rootfs", error -19VFS: Cannot open root device
"ubi0:rootfs" or unknown-block(0,0): error -19
...
```

<!-- Chinese PDF p.13 -->

ケース2:実際のページサイズ 4KB;画像ページサイズ 2KB.

<!-- Chinese PDF p.13 -->

```text
[    0.517603] ubi0 error: validate_ec_hdr: bad VID header offset 2048, expected 4096
[    0.517618] ubi0 error: validate_ec_hdr: bad EC header
[    0.517626] Erase counter header dump:
[    0.517634]  magic          0x55424923
[    0.517639]  version        1
[    0.517645]  ec             0
[    0.517650]  vid_hdr_offset 2048
[    0.517657]  data_offset    4096
[    0.517664]  image_seq      2053699779
[    0.517672]  hdr_crc        0x2416c7f2
[    0.517679] erase counter header hexdump:
[    0.517701] CPU: 0 PID: 1 Comm: swapper/0 Not tainted 4.19.111 #2
```

<!-- Chinese PDF p.13 -->

ケース3:実際のページサイズ 2KB;画像ページサイズ 4KB.

<!-- Chinese PDF p.13 -->

```text
[    1.678775] ubi0: attaching mtd6
[    1.679040] ubi0 error: validate_ec_hdr: bad VID header offset 4096, expected 2048
[    1.679054] ubi0 error: validate_ec_hdr: bad EC header
[    1.679068] Erase counter header dump:
[    1.679079]  magic          0x55424923
[    1.679090]  version        1
[    1.679101]  ec             0
[    1.679110]  vid_hdr_offset 4096
[    1.679120]  data_offset    8192
[    1.679131]  image_seq      362848614
[    1.679141]  hdr_crc        0x9438b345
[    1.679157] erase counter header hexdump:
[    1.679195] CPU: 0 PID: 1 Comm: swapper/0 Not tainted 4.19.172 #8
[    1.679207] Hardware name: Rockchip RK3566 For 360 X200 (DT)
[    1.679220] Call trace:
[    1.679238]  dump_backtrace+0x0/0x178
```

<!-- Chinese PDF p.14 -->

### 2.3 UBIFSイメージは仕切りのサイズを超過します {#23-ubifs-image-exceeds-partition-size}

<!-- Chinese PDF p.14 -->

画像を縮小したり、パーティションを拡張したりします。 典型的な間違い:

<!-- Chinese PDF p.14 -->

```text
[    2.121208] ubi0 error: vtbl_check: too large reserved_pebs 824, good PEBs 767
[    2.121295] ubi0 error: vtbl_check: volume table check failed: record 0, error 9
[    2.121338] Volume table record 0 dump:
[    2.121375]  reserved_pebs   824
[    2.121412]  alignment       1
[    2.121449]  data_pad        0
[    2.121529]  vol_type        1
[    2.121568]  upd_marker      0
[    2.121605]  name_len        6
[    2.121642]  name            rootfs
[    2.121680]  crc             0x9ab0c6a3
[    2.122162] ubi0 error: ubi_attach_mtd_dev: failed to attach mtd3, error -22
[    2.122278] UBI error: cannot attach mtd3
```

<!-- Chinese PDF p.14 -->

### 2.4 UBIFSファームウェアテールは破損しています {#24-ubifs-firmware-tail-is-corrupted}

<!-- Chinese PDF p.14 -->

この問題は、さらなる調査が必要です。 典型的な間違い:

<!-- Chinese PDF p.14 -->

```text
[    1.867789] ALSA device list:
[    1.867830]   #7: Loopback 1
[    1.916907] UBIFS (ubi0:0): UBIFS: mounted UBI device 0, volume 0, name "rootfs", R/O mode
[    1.917010] UBIFS (ubi0:0): LEB size: 126976 bytes (124 KiB), min./max. I/O unit sizes: 2048 bytes/2048
bytes
[    1.917061] UBIFS (ubi0:0): FS size: 103231488 bytes (98 MiB, 813 LEBs), journal size 9023488 bytes (8
MiB, 72 LEBs)
[    1.917106] UBIFS (ubi0:0): reserved for root: 0 bytes (0 KiB)
[    1.917155] UBIFS (ubi0:0): media format: w4/r0 (latest is w5/r0), UUID 1C1DDBB4-77E6-4AA9-855F-
ED8F10EB5916, small LPT model
```

<!-- Chinese PDF p.14 -->

### 2.5 UBIFSジャーナル予約が大きすぎる {#25-ubifs-journal-reservation-is-too-large}

<!-- Chinese PDF p.14 -->

UBIFSは、ジャーナルファイルシステムです。小さなパーティションの大きすぎるジャーナルは、マウントを防ぐことができます。このパラメータを調整することを検討してください。

<!-- Chinese PDF p.14 -->

```text
-j, --jrn-size=SIZE       journal size
```

<!-- Chinese PDF p.14 -->

典型的なエラーメッセージ:

<!-- Chinese PDF p.14 -->

```text
[root@RV1126_RV1109:/]# mount -t ubifs /dev/ubi2_0 /record/
[   65.788339] UBIFS error (ubi2:0 pid 890): ubifs_read_superblock: mount: mounting /dev/ubi2_0 on
/record/ failed: Invalid argument
too large journal size (8388608 bytes), only 3555328 bytes available in the main area
[   65.78[root@RV1126_RV1109:/]# 8394] UBIFS error (ubi2:0 pid 890): ubifs_read_superblock: bad
superblock, error 1
[   65.788413]  magic          0x6101831
[   65.788434]  crc            0x663d9574
[   65.788455]  node_type      6 (superblock node)
[   65.788475]  group_type     0 (no node group)
[   65.788493]  sqnum          1
[   65.788512]  len            4096
[   65.788531]  key_hash       0 (R5)
[   65.788620]  key_fmt        0 (simple)
[   65.788639]  flags          0x4
[   65.788660]  big_lpt        0
[   65.788684]  space_fixup    1
[   65.788706]  min_io_size    2048
[   65.788728]  leb_size       126976
[   65.788755]  leb_cnt        39
[   65.788773]  max_leb_cnt    2048
[   65.788786]  max_bud_bytes  8388608
[   65.788799]  log_lebs       5
[   65.788812]  lpt_lebs       2
[   65.788826]  orph_lebs      1
[   65.788838]  jhead_cnt      1
[   65.788851]  fanout         8
[   65.788864]  lsave_cnt      256
[   65.788877]  default_compr  1
[   65.788890]  rp_size        0
[   65.788905]  rp_uid         0
[   65.788918]  rp_gid         0
[   65.788931]  fmt_version    4
[   65.788945]  time_gran      1000000000
[   65.788961]  UUID           DBC08BA0-15FE-49BD-BC47-8A9200F1D625
```

<!-- Chinese PDF p.15 -->

### 2.6 UBIブロック上のSquashFSはZLIBサポートを欠いています {#26-squashfs-on-ubi-block-lacks-zlib-support}

<!-- Chinese PDF p.15 -->

CONFIG_SQUASHFS_ZLIBを有効にします。 典型的な間違い:

<!-- Chinese PDF p.15 -->

```text
[    4.564088] rockchip-mipi-dphy-rx: No link between dphy and sensor
[    4.564102] rkisp0: update sensor failed
[    4.564181] ALSA device list:
[    4.564191]   #0: rockchip,rk809-codec
[    4.564200]   #7: Loopback 1
[    4.566057] squashfs: SQUASHFS error: Filesystem uses "zlib" compression. This is not supported
[    4.566158] List of all partitions:
[    4.566179] fd00           31792 ubiblock0_0
[    4.566181]  (driver?)
[    4.566196] No filesystem could mount root, tried:
[    4.566197]  squashfs
[    4.566206]
[    4.566225] Kernel panic - not syncing: VFS: Unable to mount root fs on unknown-block(253,0)
[    4.570008] CPU: 3 PID: 1 Comm: swapper/0 Not tainted 4.19.149 #3
[    4.570547] Hardware name: Generic DT based system
[    4.570993] [<b010f47c>] (unwind_backtrace) from [<b010b9a8>] (show_stack+0x10/0x14)
[    4.571677] [<b010b9a8>] (show_stack) from [<b0827b68>] (dump_stack+0x90/0xa4)
[    4.572317] [<b0827b68>] (dump_stack) from [<b01264fc>] (panic+0x114/0x2a0)
[    4.572962] [<b01264fc>] (panic) from [<b0c013a8>] (mount_block_root+0x2a4/0x2f4)
[    4.573629] [<b0c013a8>] (mount_block_root) from [<b0c015d0>] (prepare_namespace+0x150/0x1
```

<!-- Chinese PDF p.16 -->

### 2.7 UBIFSイメージは、大きさの空席時にマウントできません。 {#27-ubifs-image-cannot-mount-on-an-undersized-empty-partition}

<!-- Chinese PDF p.16 -->

最小 UBIFS パーティション:

<!-- Chinese PDF p.16 -->

```text
Minimum block num = 4（固定预留） + B + 17  /* B - 为坏块替换预留的 f1ash blocks,与 ubiattach - b 参数相
关 */
```

<!-- Chinese PDF p.16 -->

ubiattach ログから値を決定します。例えば:

<!-- Chinese PDF p.16 -->

```text
ubi4: available PEBs: 7, total reserved PEBs: 24, PEBs reserved for bad PEB handling: 20   /* B = 20 */
```

<!-- Chinese PDF p.16 -->

利用可能なPEB +パーティションの合計予約済みPEBが最小ブロック数未満の場合、マウントレポート:

<!-- Chinese PDF p.16 -->

```text
mount: mounting /dev/ubi4_0 on userdata failed: Invalid argument
```

<!-- Chinese PDF p.16 -->

### 2.8 UBIFS用LZOまたはZLIB {#28-lzo-or-zlib-for-ubifs}

<!-- Chinese PDF p.16 -->

RK SDK は、デフォルトで LZO 圧縮を使用します。1 つのソース例では、103M は 80M に圧縮します。ZLIB は同様の比率を持っています。より高い圧縮比が必要な場合は SquashFS を使用してください。

<!-- Chinese PDF p.16 -->

### 2.9 UBIFS画像を拡大し、パーティションサイズを上回る {#29-expanded-ubifs-image-exceeds-partition-size}

<!-- Chinese PDF p.16 -->

UBIFS画像は、通常、オートサイズを使用します。次のコマンドで使用されている設定の画像サイズを指定すると、拡張されたイメージがパーティションを上回る可能性があります。

<!-- Chinese PDF p.16 -->

```text
ubinize -o ubi.img -m 2048 -p 128kiB -O 2048 ubinize.cfg

//ubinize.cfg
[ubifs]
  mode=ubi
  image=ubifs.img
  vol_id=0
  vol_size=192MB                // ⽆需指定⼤⼩，使⽤ autoresize 特性
  vol_type=dynamic
  vol_name=rootfs
  vol_flags=autoresize
```

<!-- Chinese PDF p.16 -->

典型的なエラーメッセージ:

<!-- Chinese PDF p.16 -->

```text
[    2.345243] ubi0: attaching mtd2
[    2.415631] ubi0: scanning is finished
[    2.419742] ubi0 error: vtbl_check: too large reserved_pebs 1586, good PEBs 699
[    2.419785] ubi0 error: vtbl_check: volume table check failed: record 0, error 9
[    2.419792] Volume table record 0 dump:
[    2.419798]  reserved_pebs   1586
[    2.419803]  alignment       1
[    2.419808]  data_pad        0
[    2.419813]  vol_type        1
[    2.419818]  upd_marker      0
[    2.419823]  name_len        6
[    2.419829]  name            rootfs
[    2.419835]  crc             0x23e79a61
[    2.420000] ubi0 error: ubi_attach_mtd_dev: failed to attach mtd2, error -22
[    2.420024] UBI error: cannot attach mtd2
```

<!-- Chinese PDF p.17 -->

UBIFS は、変更された GPT を loader モードでアップグレードした後にマウントできません。 RK SDK MTD ブート方式では、GPT の変更によるローダーモードのアップグレードが、U-Boot が起動したときに古い不正ブロックマッピングを使用して、対象ファームウェアを記述します。 loader-mode は、変更されていない GPT レイアウトのみをサポートするため、アップグレードをロードします。 それ以外の場合は、マスクロームモードに切り替えます。 誤ったアップグレード後の典型的なログ — ケース1:

<!-- Chinese PDF p.17 -->

```text
[    0.659432] ubi0: attaching mtd3
[    1.264467] ubi0: scanning is finished
[    1.271151] ubi0 warning: ubi_read_volume_table: static volume 0 misses 1 LEBs - corrupted
[    1.302342] ubi0: volume 0 ("rootfs") re-sized from 613 to 636 LEBs
[    1.303492] ubi0: attached mtd3 (name "rootfs", size 85 MiB)
[    1.303526] ubi0: PEB size: 131072 bytes (128 KiB), LEB size: 126976 bytes
[    1.303533] ubi0: min./max. I/O unit sizes: 2048/2048, sub-page size 2048
[    1.303540] ubi0: VID header offset: 2048 (aligned 2048), data offset: 4096
[    1.303547] ubi0: good PEBs: 677, bad PEBs: 3, corrupted PEBs: 0
[    1.303559] ubi0: user volume: 1, internal volumes: 1, max. volumes count: 128
[    1.303568] ubi0: max/mean erase counter: 1/0, WL threshold: 4096, image sequence number:
980761742
[    1.303578] ubi0: available PEBs: 0, total reserved PEBs: 677, PEBs reserved for bad PEB handling: 37
[    1.303599] ubi0: background thread "ubi_bgt0d" started, PID 80
```

<!-- Chinese PDF p.17 -->

ケース2:

<!-- Chinese PDF p.17 -->

```text
[11:34:08:931][    0.661124] ubi0: attaching mtd6
[11:34:08:931][    0.662524] ubi0 error: ubi_attach: bad image sequence number 67638577 in PEB 1,
expected 980761742
[11:34:08:931][    0.662571] Erase counter header dump:
[11:34:08:931][    0.662578]  magic          0x55424923
[11:34:08:931][    0.662584]  version        1
[11:34:08:931][    0.662590]  ec             0
[11:34:08:931][    0.662595]  vid_hdr_offset 2048
[11:34:08:931][    0.662601]  data_offset    4096
[11:34:08:931][    0.662606]  image_seq      67638577
[11:34:08:947][    0.662611]  hdr_crc        0x3a381cee
[11:34:08:947][    0.662616] erase counter header hexdump:
[11:34:08:949][    0.662645] ubi0 error: ubi_attach_mtd_dev: failed to attach mtd6, error -22
[11:34:08:949][    0.662675] UBI error: cannot attach mtd6
[11:34:08:949][    0.662691] UBI: block: can't open volume on ubi0_-1, err=-19
```

<!-- Chinese PDF p.18 -->

### SPI NORの2.10 UBIFSサポート {#210-ubifs-support-on-spi-nor}

<!-- Chinese PDF p.18 -->

重要:SPI NORは、JFFS2を書き込み可能なファイルシステムとして使用することをお勧めします。 カーネルの設定:

<!-- Chinese PDF p.18 -->

```text
CONFIG_MTD_SPI_NOR_USE_4K_SECTORS = n
```

<!-- Chinese PDF p.18 -->

画像を生成します。

<!-- Chinese PDF p.18 -->

```text
mkfs.ubifs -r data/ -m 1 -e 65408 -c 62 userdata.ubifs
ubinize -o ubi.img -m 1 -p 64KiB -O 64 ubinize_userdata.cfg

(cid:0)(cid:0)(cid:0)(cid:0)(cid:0)(cid:0)(cid:0)  ubifs cat ubinize_userdata.cfg
[userdata-volume]
mode=ubi
image=userdata.ubifs
vol_id=0
vol_size=2MiB
vol_type=dynamic
vol_name=userdata
vol_flags=autoresize
```

<!-- Chinese PDF p.18 -->

説明: 4KB 消去は c->leb_size < UBIFS_MIN_LEB_SZ からサポートできません。 UBIFS_MIN_LEB_SZ は 15KB ですが、 leb_size は MTD プロパティに依存します。

<!-- Chinese PDF p.18 -->

### 2.11 破損した UBIFS ユーザデータに対するフォーマットベースの回復 {#211-formatting-based-recovery-for-damaged-ubifs-userdata}

<!-- Chinese PDF p.18 -->

提案されたuserdata低レベルフォーマットの回復機構:

- 頻繁に書かれたファイルを1つのパーティションに保ちます。
- そのパーティションに復元できないファイルを保存しないでください。
- マウントが失敗した場合は、パーティションをフォーマットし、重要なデータを再生して、デバイスが実行し続けることができます。

参照の書式設定コマンド:

<!-- Chinese PDF p.18 -->

```text
ubidetach -m 7
ubiformat -y /dev/mtd7
ubiattach /dev/ubi_ctrl -m 7 -d 7
ubimkvol /dev/ubi7 -N userdata -m
mount -t ubifs /dev/ubi7_0 /userdata
```

<!-- Chinese PDF p.19 -->

### 2.12 誤りによるUBIFSの失敗 vol_name {#212-ubifs-failure-due-to-incorrect-vol_name}

<!-- Chinese PDF p.19 -->

異常なログ:

<!-- Chinese PDF p.19 -->

```text
[    6.278922] VFS: Cannot open root device "ubi0:rootfs" or unknown-block(0,0): error -19
[    6.278943] Please append a correct "root=" boot option; here are the available partitions:
```

<!-- Chinese PDF p.19 -->

説明: rootfs パーティションの vol_name は rootfs として定義されていない。

<!-- Chinese PDF p.19 -->

### 2.13 UBIのSquashFSのための長いブートの時間 {#213-long-boot-time-for-squashfs-on-ubi}

<!-- Chinese PDF p.19 -->

SPI NAND 製品は、ブート時間にファイルシステムの信頼性を優先する製品では、ソースは SquashFS 用の UBI イメージを作成するときに静的なボリュームを推薦します。そのため、スタートアップはファイルシステムの完全性を検証します。ソースに記載されている RK SDK はデフォルトで有効です。変更する場合は、データ統合性検証を自分で維持してください。

問題:顧客およびローカルのソーステストは、SPI NAND UBI画像のSquashFSが10MBからロードされるまで約1秒かかります。 50MB UBIパーティションは5秒かかることがあります。 これらは、ArmSoM測定ではなく、ソーステストです。

解析: UBI画像は静的または動的ボリュームを使用することができます。静的なボリュームは読み取り専用であり、その起動マウントは全画像のCRCをチェックします。カーネル/initramdiskなどのファイルシステムなしで画像の追加検証に適しています。動的ボリュームは読書と書き込みをサポートしています。

UBIFS のドキュメントでは、動的ボリュームが同じサイズの静的ボリュームよりもアクセスが速い理由を尋ねます。 静的UBIのボリュームは、もともと設定ファイルなどのデータブロブ用に意図されていました。 保存したデータをCRC-32で保護し、実際の長さを知る 例えば、127KiB LEB で作られた 254KiB 静的ボリューム /dev/ubi0_1 と 200KiB ファイルを含むファイル全体が読み込まれると、200KiB を正確に返します。 動的ボリュームは254KiBを返します。 静的なボリュームは、したがって、ブロブを保存しやすくなります。 UBIはCRC-32チェックサムを検証しなければならないため、遅くなります。 UBIFS の読み込み専用で静的ボリュームを使用するには推奨されません。 UBIFS は、保存した情報を CRC-32 で保護しているため、別の静的なボリュームチェックは、マウントを遅くするだけです。

したがって、そのソースは、すでに独自のCRC保護を持っているUBIFSをチェックする余分な静的容積CRCに対して助言します。 同じ理由で:

<!-- Chinese PDF p.20 -->

SquashFSは起動時に画像全体が整合性を検証しないため、UBIイメージの静的ボリュームを推薦します。

ソーステスト:

TEST01 — ブート時間: RV1106 SPI NANDとSquashFSを含む動的ボリュームのUBIイメージが正常に起動しました。 スタートアップは、データ書き込みオーバーヘッド(読み取り専用)を追加し、冗長CRCチェックを外す 復元通常の読み込み時間。

TEST02 — 静的完全性チェックなしでSquashFS圧縮/分解: 動的ボリュームでSquashFS UBIイメージを作成, ターゲットファイルを見つけ、いくつかのバイトを変更, 画像をプログラム, その後、ブート後にそれを読みます. ファイルデータが確かに破損しました. ソースは、「ubifsには整合性チェックはありません」と結論付けます; この名前はSquashFSテストコンテキストと競合し、ソースの曖昧さとして保存されます, 支持されていません.

TEST03 — 静的な検証を追加します。SquashFS UBIイメージを静的ボリュームで作成し、ターゲットファイル内のバイトを変更し、プログラムをプログラムしてから起動後に読みます。UBIは起動時に画像をスキャンし、次のエラーをプリントします。

<!-- Chinese PDF p.20 -->

```text
[    6.358100] ubi0 warning: ubi_eba_read_leb: CRC error: calculated 0xae6dc941, must be 0xf62e2df5
[    6.358212] ubi0 warning: ubi_open_volume: volume 0 on UBI device 0 is corrupted
```

<!-- Chinese PDF p.20 -->

付録:静的から動的に変更:

<!-- Chinese PDF p.20 -->

```text
[rootfs-volume]
mode=ubi
image=rootfs.squashfs
vol_id=0
vol_size=60MiB
vol_type=static
vol_name=rootfs
vol_alignment=1
vol_flags=autoresize
```

<!-- Chinese PDF p.20 -->

次のように変更します。

<!-- Chinese PDF p.21 -->

```text
[rootfs-volume]
mode=ubi
image=rootfs.squashfs
vol_id=0
vol_size=60MiB
vol_type=dynamic
vol_name=rootfs
vol_alignment=1
vol_flags=autoresize
```

<!-- Chinese PDF p.21 -->

### 2.14 UBIFS 4KBのページは、同等サイズのパーティションで2KBページよりも多くのオーバーヘッドを消費します {#214-ubifs-4kb-pages-consume-more-overhead-than-2kb-pages-in-equal-sized-partitions}

<!-- Chinese PDF p.21 -->

想定される: UBIFS はアルゴリズムの固定数のフラッシュブロックを保有します。したがって、平等なパーティション容量では、4KB ページのデバイスは、より多くのオーバーヘッドスペースを消費します。

<!-- Chinese PDF p.21 -->

### 2.15 UBIFS df は、スペースを少し報告します {#215-ubifs-df-reports-little-space}

<!-- Chinese PDF p.21 -->

UBIFSコミュニティセクション「dfレポートが少ない空きスペースがないの?」を参照してください。 UBIFSは、オーバーヘッド、圧縮、アルゴリズムを考慮する必要があります。 ストレージ可能なデータ容量を正確に予測し、保守的に推定することはできません。 したがって、実際の転送データは、その値を超える可能性がありますが、より少ないスペースを報告するが表示されます。

<!-- Chinese PDF p.21 -->

### 2.16 JFFS2はゆっくり取付けます {#216-jffs2-mounts-slowly}

<!-- Chinese PDF p.21 -->

JFFS2は起動時にゴミ収集を行います。これは固有の動作です。lsも遅くなり、パフォーマンスは使用して劣化します。

<!-- Chinese PDF p.21 -->

### 2.17 JFFS2の仕切りは消去しません {#217-jffs2-partition-not-erased}

<!-- Chinese PDF p.21 -->

アップグレードツールを更新します。新しいバージョンは、JFFS2イメージを認識し、アップグレード前にパーティションを消去します。

<!-- Chinese PDF p.21 -->

```text
mount -t jffs2 /dev/block/by-name/userdata /userdata
[    2.232850] jffs2: Empty flash at 0x002c1204 ends at 0x002c2000
[    2.232931] jffs2: CLEANMARKER node found at 0x002c2000, not first node in block (0x002c0000)
[    2.233065] jffs2: Empty flash at 0x002c200c ends at 0x002c3000
[    2.233075] jffs2: CLEANMARKER node found at 0x002c3000, not first node in block (0x002c0000)
[    2.233428] jffs2: Empty flash at 0x002c300c ends at 0x002c4000
```

<!-- Chinese PDF p.21 -->

### 2.18 JFFS2はSPI NOR 4Kの消去と競合 {#218-jffs2-conflicts-with-spi-nor-4k-erases}

<!-- Chinese PDF p.21 -->

JFFS2は、少なくとも8KB消去アライメントを必要としています。SPI NORカーネルフレームワークは、4KBまたは64KBアライメントをサポートしています。したがって、JFFS2を使用するには、CONFIG_MTD_SPI_NOR_USE_4K_SECTORSを有効にしないでください。64KB消しアライメントを使用してください。

<!-- Chinese PDF p.22 -->

### 2.19 YAFFSは推奨しておりません。 {#219-yaffs-is-not-recommended}

<!-- Chinese PDF p.22 -->

ソースは、オープンソースコミュニティがもはやそれを維持しないようにするYAFFSを強く推奨し、UBIFSに移動することを強く推奨します。 これは、ソースの推奨事項であり、新しく検証されたメンテナンス・スタタス・クレームではありません。

<!-- Chinese PDF p.22 -->

### 2.20 RKソリューションはYAFFS2をサポートしていません {#220-rk-solution-does-not-support-yaffs2}

<!-- Chinese PDF p.22 -->

理由:

- UBIFS の RK SPI NAND サポートは比較的完了です。 UBIFS は推奨されます。
- YAFFS2は、OOBの操作を実行し、複数のページを書き込みます。 現在のソーステストは、互換性が見つかりました。

顧客開発のYAFFSサポートでは、ソースは独立した開発のためのコントローラーのドライバーをリストします:

- Kernel 4.19以前:ドライバ/rfkash/(ソースのスペル;使用前に確認)。
- カーネル 5.10: drivers/spi/spi-rockchip-sfc.c。

<!-- Chinese PDF p.22 -->

### 2.21 EXTは、このNANDソリューションでは使用できません。 {#221-ext-cannot-be-used-with-this-nand-solution}

<!-- Chinese PDF p.22 -->

EXTには、NANDのR&DやNANDデバイスに必要な摩耗のレベリング、データリフレッシュ、不正ブロック管理、その他のアルゴリズムにはFTLの対応ができません。

<!-- Chinese PDF p.22 -->

### 2.22 EXT2 SPI NORのサポート {#222-ext2-support-on-spi-nor}

<!-- Chinese PDF p.22 -->

警告:摩耗の水平になること無し;慎重に使用して下さい。消去の直線は4KBです。

<!-- Chinese PDF p.22 -->

CONFIG_MTD_SPI_NOR_USE_4K_SECTORSを有効にします。 SPI NORは、mtdblockデバイスを介してパーティションをマウントすることにより、ext2をサポートしています。 頻繁なファイルシステム書き込みを避けます。 ソースは、100Kサイクルの典型的なSPI NOR P / E(消去/書き込み)耐久性を与えます。 実際の製品寿命を独立して評価します。

<!-- Chinese PDF p.22 -->

### 2.23 EXT2は、後読み/書き込み性能を削減し、廃棄を欠きます {#223-ext2-lacks-discard-reducing-later-readwrite-performance}

<!-- Chinese PDF p.22 -->

ソースは、それが考慮したLinuxのバージョンを含むdiscardサポートが欠けている状態です。すべてのフラッシュスペースが使用されている場合、ファイルを削除すると、inodeのみが変更され、スペースを解放するために、アンダーリーストレージに通知しません。したがって、過度に占有されたスペースは、そのように再宣言することはできません。

推奨事項:ファイルを再使用し、頻繁に作成を避け、すべてのスペースを埋め続ける大きなファイルを避ける。 無効にすると、ディスクの定期的なフォーマットを検討してください:mkfs.ext2は、ディスクを解放するために廃棄します。 代わりにext4に移行し、ディスクアルドでマウントします。 これらは、ソースバージョンステートメントです。 実際のファイルシステムツール、適応する前にドライバやカーネルの動作を確認します。

<!-- Chinese PDF p.23 -->

### 2.24 SquashFS圧縮方法と効率性 {#224-squashfs-compression-methods-and-efficiency}

<!-- Chinese PDF p.23 -->

以下は、予備参照のみです。圧縮効率はデータタイプやその他の要因に依存します。

<!-- Chinese PDF p.23 -->

| 方法 | 比率 | 圧縮MB/s | 圧縮MB/s |
| --- | --- | --- | --- |
| ジップス | 2.92 | 15 | 128 |
| トピックス | 2.64 | 9.5 | 217 |
| リファレンス | 2.12 | 94 | 218 |
| サインイン | 3.43 | 5.5 | 35 |
| ツイッター 256 KB | 3.53 | 5.4 | 40 |
| zstd 1 の | 2.71 | 96 | 210 |
| zstd 5 の特長 | 2.93 | 69 | 198 |
| zstd 10の特長 | 3.01 | 41 | 225 |
| zstd 15の特長 | 3.13 | 11.4 | 224 |
| zstd 16 256 KBの | 3.24 | 8.1 | 210 |

<!-- Chinese PDF p.23 -->

データのソース: スカッシュ: zstd サポートを追加します。

<!-- Chinese PDF p.23 -->

## 3. . EMMCの問題 {#3-emmc-issues}

<!-- Chinese PDF p.23 -->

### 3.1 カーネルにおける EMMC 通信エラーの断続化 {#31-intermittent-emmc-communication-errors-in-the-kernel}

<!-- Chinese PDF p.23 -->

いくつかの原因は可能です。 ソースに遭遇したケースには、以下が含まれます。

VDDI 外部キャパシタンスも小さい。 EMMC コントローラーは、一般的に LDO を介して VCCQ から派生する 1.2V の動作電圧を必要とします。 VDDI のコンデンサーはこの 1.2V 供給をろ過します。 ほとんどのEMMCパッケージは既にVDDIに小さい内部コンデンサーを接続しますが、異なった製造業者およびモデルは別のコントローラーおよび内部コンデンサーの価値を、従って外的なVDDIのキャパシタンスの条件は異なります。 典型的な源の条件:

<!-- Chinese PDF p.23 -->

| 操作モード | VDDIのキャパシタンス |
| --- | --- |
| HS400 | 1 - 2.2uF (一部デバイス2-4.7uF) |
| 非HS400モード | 温度:40°C |

<!-- Chinese PDF p.23 -->

デバイスAが機能する理由を、Bで置き換える理由は、大きさで分類または失敗した外部VDDIコンデンサが断続的な通信エラーを生成する理由を説明することができます。

<!-- Chinese PDF p.24 -->

提案されたVDDIのキャパシタンス値(上限かそれに近い使用して下さい):

<!-- Chinese PDF p.24 -->

| プラットフォーム | 操作モード | VDDIのキャパシタンス |
| --- | --- | --- |
| RK3399 | HS400 | 仕様: 2.2uF |
| 他のプラットフォーム | HS200、DDR50、SDR 50 | ワンフ |

<!-- Chinese PDF p.24 -->

ホスト側VCCQコンデンサを欠損または大きさで分類します。EMMC 5.1は、非常に迅速に読み書きします。より高い容量は通常、より高速に書き込みます。 VCCとVCCQ過渡電流は、400mA(ほとんどのデバイスの場合、200mA)を超えることがあります。十分なホストサイドのVCCQ静電容量なしで、VCCQは起動時にも、EMMCがエラーを読み取ります。

EMMC DATA ライン上のESDデバイス。SDカードはESDデバイスが必要ですが、EMMCはボードにはんだ付けされ、熱プラグがないので、ソースは追加のESDデバイスが不要なと言います。 過剰なESDキャパシタンスは、厳しい歪み信号を発生させ、HS400 / HS200エラーを引き起こします。

EMMC CLK/CMDはHDMIなどの高速信号に近くすぎます。干渉により通信エラーが発生することがあります。

CMD/CLK の非等しい EMMC の跡の長さそして大きいシリーズ抵抗。 HS200 および HS400 は両方 200MHz 時計を使用します。 これらの条件は有効な読データ窓を狭くし、間違いを電圧および温度変化としてより多分させます。

<!-- Chinese PDF p.24 -->

### 3.2 EMMCがアップグレード中に欠落または検証が失敗 {#32-emmc-missing-or-verification-fails-during-upgrade}

<!-- Chinese PDF p.24 -->

いくつかの原因は可能です。VCCQの不適切な選択:VCCQは1.8Vおよび3.3Vを支え、ホストI/Oはそれに応じて構成されなければなりません。選択I/Oは一般にVCCか地面に縛られます;回路図を相談して下さい。

<!-- Chinese PDF p.24 -->

| VCCQの電圧 | ホストI/Oモード | 結果発表 |
| --- | --- | --- |
| 1.8V | 1.8V | ノーマル |
| 1.8V | 3.3V | 動作しない |
| 3.3V | 1.8V | 速度が低い場合、速度の誤差が高速で動作する |
| 3.3V | 3.3V | ノーマル |

<!-- Chinese PDF p.24 -->

不十分なVDDIの容量:以前のVDDIの議論を参照してください(ソースのクロスリファレンスは「1.1」と言います)。

EMMCはんだ付けするか、または装置損傷:あるDNU/NCの球は予約され、地面かCCQに内部的に接続されるかもしれません。PCBの他のI/Oに接続することはある特定のモデルのデータをか力短くすることができます。貧しい手動はんだ付けることは検出を防ぐことができます。部品内の余分な退潮の温度か湿気はそれを傷つけ、ホストの検出を防ぐことができます。

<!-- Chinese PDF p.25 -->

### 3.3 EMMC の損傷かファームウェアの損失使用の後で {#33-emmc-damage-or-firmware-loss-after-use}

<!-- Chinese PDF p.25 -->

主要な源の場合:

EMMC 装置欠陥は一般に 2 つの部門に落ちます:

<!-- Chinese PDF p.25 -->

**1.** 個々のデバイスは、悪ブロックによるデータ破損を発生させるため、ホストファームウェアを再プログラミングすると修復する場合があります。EMMC内部ファームウェアが故障した場合は、デバイスを交換する必要があります。 ソースは、ArmSoM測定速度ではなく、一般的に1千未満の故障確率を報告します。

<!-- Chinese PDF p.25 -->

**2.** EMMCファームウェアの不具合は、より高故障率で、広範なデータ損失やファームウェアの故障を引き起こす可能性があります。 これは、EMMCファームウェアやデバイス再初期化を更新するためにFFUが必要です。

過剰なシステムで排出された持久力は、アプリケーション/Androidの設計や構成が悪いと、ランダムなログ書き込みが過剰に生成できます。EMMCの書き込み増幅は大きくなります:1KBログ書き込みには、16KBページの書き込みが必要です。さらに、ファイルシステムの更新、合計3つの書き込みまたはソース例の48KB。

EMMC 5.1 EXT CSD は、持久力情報を公開します。DEVICE_LIFE_TIME_EST_TYP_B [269]、PRE_EOL_INFO [267]、DEVICE_LIFE_TIME_EST_TYP_B [268]。 重複した TYPE_B の名前は、無声に修正されていないソースのスペルです。 EXT CSD を次のように読みます:

<!-- Chinese PDF p.25 -->

**1.** mmc-utils で読み込み、ユーティリティヘルプを参照してください。

<!-- Chinese PDF p.25 -->

**2.** Linuxコンソールでは、EMMC ext_csdノードをネストします。その場所はシステムによって異なります。ソースに記載されているように、ext_csdを見つけてください。

<!-- Chinese PDF p.25 -->

```text
cat /sys/kernel/debug/mmc0/mmc0:0001/ext_csd
```

<!-- Chinese PDF p.25 -->

**3.** マスクロームアップグレードモードでは、ファイル名にdump_ext_csdが含まれているデバッグローダーをダウンロードします。シリアルポートはEXT CSD情報を出力します。

Linux のアップグレードツール & Android_Console_Tool:

<!-- Chinese PDF p.25 -->

```text
db xxxloaderxxx.bin
```

<!-- Chinese PDF p.25 -->

アンドロイドツール:

<!-- Chinese PDF p.25 -->

![3.3 EMMC の損傷またはファームウェアの損失 使用後の: 中国元の図、ページ 25](/docs/rockchip-storage-faq/assets/cn-p025-figure-01.webp)

※3 EMMC ダメージやファームウェアの損失などの使用後の中国オリジナルフィギュア、ページ25*

<!-- Chinese PDF p.25 -->

EXT CSDの耐久性情報:

<!-- Chinese PDF p.26 -->

DEVICE_LIFE_TIME_EST_TYP_B [269] と DEVICE_LIFE_TIME_EST_TYP_B [268] レコードEMMCプログラム/消去の耐久性; テーブルを参照してください。 両方の識別子は、ソースのスペルを保持します。

<!-- Chinese PDF p.26 -->

| 値 | 説明 |
| --- | --- |
| 0x00 | 定義されていない |
| 0x01 | 0% -使用される10%装置寿命 |
| 0x02 | 使用される10% -20%装置寿命 |
| 0x03 | 20% -30% 使用される装置寿命 |
| 0x04 | 30% -使用される40%装置寿命 |
| 0x05 | 40% - 50% 使用される装置寿命 |
| 0x06 | 50% -使用される60%装置寿命 |
| 0x07 | 60% - 70% 使用される装置寿命 |
| 0x08 | 70% - 80% 使用される装置寿命 |
| 0x09 | 80% -使用される90%装置寿命 |
| 0x0A | 90% -使用される100%装置寿命 |
| 0x0B | 想定される機器寿命を最大に |
| スタッフ | 予約済み |

<!-- Chinese PDF p.26 -->

PRE_EOL_INFO [267] は、EMMC の予約ブロックが排気されているかどうかを示します。テーブルを参照してください。

<!-- Chinese PDF p.26 -->

| 値 | 事前ソリューション | 説明 |
| --- | --- | --- |
| 0x00 | 未定義 |   |
| 0x01 | ノーマル | ノーマル |
| 0x02 | インフォメーション | 保存ブロックの80%を消費 |
| 0x03 | 緊急事態 |   |
| 日 時 分 時 分 時 分 時 分 時 分 時 分 時 分 時 分 時 分 時 分 時 分 時 分 時 分 時 分 時 分 時 分 時 分 時 分 時 分 時 分 時 分 時 分 時 分 分 分 時 分 時 分 時 分 分 時 分 分 分 時 分 時 時 分 分 分 時 分 時 時 分 時 時 時 時 時 時 時 時 時 時 時 時 時 分 時 時 時 時 時 時 時 時 時 時 分 時 時 時 分 時 分 分 分 時 時 時 時 時 時 時 時 時 時 時 分 分 時 時 時 分 分 時 時 時 分 分 分 時 時 時 時 時 時 時 時 時 時 時 時 時 時 時 時 時 時 時 時 時 時 時 時 時 時 分 分 時 時 時 | 予約済み |   |

<!-- Chinese PDF p.26 -->

OTAの電源損失: ソースは、7.1の直後にAndroidリリースがファイルではなくシステムパーティションブロックを更新すると言う。 OTAの間の予想外の電力損失は、したがって、システムパーティションを破損させる可能性があります。

<!-- Chinese PDF p.26 -->

### 3.4 EMMCは、アップグレード後のマスクロームに残ります {#34-emmc-remains-in-maskrom-after-upgrading}

<!-- Chinese PDF p.26 -->

EMMC のはんだ付けか PCB 問題: 8 ビット モードの BOOTROM のブート。 EMMC D1-D7 ラインが正しく接続されていない場合は、8 ビットモードは動作しません。 貧しいはんだ付け:

<!-- Chinese PDF p.27 -->

個々のサンプルだけに失敗した場合、悪いはんだ付けは通常の原因です。

PCBの問題:すべてのサンプルが失敗した場合、PCBを疑う場合、例えばRFUまたはDNUの球によってルーティングされたデータ トレース。

<!-- Chinese PDF p.27 -->

![3.4 EMMCは、アップグレード後のマスクロームに残ります:中国オリジナルの図、ページ27](/docs/rockchip-storage-faq/assets/cn-p027-figure-01.webp)

※4 EMMCは、アップグレード後のマスクロームに残ります。中国オリジナルフィギュア、27ページ*

<!-- Chinese PDF p.27 -->

ミスや不在のuboot/trust: が誤ったオフセットで不在かプログラムされていると、MiniloaderはU-Bootを起動し、マスクROMのアップグレードモードに戻りません。シリアルログはMiniloaderを起動して再起動します。

<!-- Chinese PDF p.27 -->

## 4. . フラッシュの問題 {#4-flash-issues}

<!-- Chinese PDF p.27 -->

### 4.1 フラッシュ読み取り/書き込み速度 {#41-flash-readwrite-rates}

<!-- Chinese PDF p.27 -->

一般テスト(最適): スペースの少なくとも 10MB をテストするために dd を使用して下さい。

<!-- Chinese PDF p.28 -->

| デバイスタイプ | 試験環境 | 順次読み込み | 連続書き込み |
| --- | --- | --- | --- |
| SLC のナンド | Linux | 16MB/s (IO 30MHz) | 4MB/s (IO 30MHz) |
| SPI ナンド | Linux | 10.8MB/s (IO 80MHz) | 4.0 MB/s (IO 48MHz) |
| SPI ノル | Linux | 24.0MB/s (IO 80MHz) | 100~200 KB/s (IO 48MHz) |
| SPI ノル | RTT | 35MB/s (IO 80MHz) | 100~200KB/s (IO 80MHz) |

<!-- Chinese PDF p.28 -->

| デバイスタイプ | 試験環境 | ランダム 4K 読みます | ランダム4K書き込み |
| --- | --- | --- | --- |
| SPI ノル | RKOS | 13MB/s (IO 80MHz) | 100~200 KB/s (IO 48MHz) |

<!-- Chinese PDF p.28 -->

特別な書き込みレートテスト1(せん断飽和)、ソース環境:

- RK3308_V10_EVB.
- カーネル4.4、64ビット。
- ユーザー パーティション: 352MB。
- フラッシュ容量: 512MB。

試験ケース:

<!-- Chinese PDF p.28 -->

```text
Sub Main
    while (1)
        crt.Screen.Send "rm /userdata/test && sync"
        crt.Screen.Send chr (13)
        crt.Sleep 2000
        crt.Screen.Send "time dd if=/dev/zero of=/userdata/test bs=1M count=350 && sync"
        crt.Screen.Send chr (13)
        crt.Screen.waitForString "real"
        crt.Sleep 2000
    wend
End Sub
```

<!-- Chinese PDF p.28 -->

結論:テストの半分の時間に十分に2.0 MB/sの書き込み速度を荷を積んだ。これはArmSoMの測定ではありません。

<!-- Chinese PDF p.28 -->

### 4.2 フラッシュ書き込み保護 {#42-flash-write-protection}

<!-- Chinese PDF p.28 -->

フラッシュは保護を書きます:

- デバイスでは通常ソフトウェア保護がサポートされていますが、実装は異なります。
- 一部のデバイスは、ハードウェアwp# ピンをサポートしています。 RK は、そのピンを直接制御できません。 必要に応じて、GPIO コントロールを使用してください。

ソースに記述されたRKストレージスキームは、書き込み保護の処理を加えません。ストレージは、統一された読み取り/書き込みインターフェイスを使用しており、完全な読み取り/書き込みトランザクションは、理論的に異常な信号によってトリガーされてはならないし、保護スキームはデバイス間でかなり異なります。

<!-- Chinese PDF p.29 -->

### 4.3ソフトウェアチップの選択は、2ダイフラッシュと互換性がありません {#43-software-chip-selection-is-incompatible-with-two-die-flash}

<!-- Chinese PDF p.29 -->

現在のソフトウェアフレームワークは、チップ選択がソフトウェアで実装されたとき、同じタイプの2つのフラッシュデバイスを含むスタックダイデバイスをサポートしていません。

<!-- Chinese PDF p.29 -->

### 4.4 ストレージの初期化が失敗した後の典型的なカーネルログ {#44-typical-kernel-logs-after-failed-storage-initialization}

<!-- Chinese PDF p.29 -->

ストレージの初期化が失敗すると、対応するMTDパーティションは作成されません。システムが非ラムディスクのルートファイルシステムをマウントしようとするまで、その後、「rootを待ちます」などのメッセージで停止します。

<!-- Chinese PDF p.29 -->

### 4.5 ストレージデバイスノードへの書き込みをエンザリングすると、メディアが到達 {#45-ensuring-writes-to-storage-device-nodes-reach-media}

<!-- Chinese PDF p.29 -->

ソースは、O_SYNC または O_DIRECT を fopen に追加するか、書き込み後に fsync を呼び出すことを示唆しています。dd イメージのアップグレードでは、 iflag=nocache と oflag=direct が推奨されます。これらのフラグは通常開いているものの、ソース名は fopen が開き、一貫性は検証のために保持され、サイレントに書き換えられません。

<!-- Chinese PDF p.29 -->

### 4.6 フラッシュデバイスを交換する {#46-replacing-flash-devices}

<!-- Chinese PDF p.29 -->

サポートリストのT/AとS/A:RK SPIフラッシュコントローラーIPはプラットフォーム間で互換性があります。 T/Aは、ストレージ検証プラットフォームで検証されたサンプルを記述します。S/Aは、対応するプラットフォームを指しています。 ソースは、製品がT/AまたはS / Aサポートでフラッシュを使用することを可能にします。

新しいNAND素材:RKは、テストプラットフォーム上で提出されたサンプルの基本的な機能と安定性を検証します。実際の製品は、デバイスの交換前後およびデバイス仕様の順守を含む追加のフラッシュテストを受けなければならない、そして予期しないパワーロスの堅牢性。 Rockchip_Developer_Guide_Linux_Flash_Open_Source_Solution_CN.pdfを参照してください。

<!-- Chinese PDF p.29 -->

### 4.7 TFTPファームウェアのダウンロード/プログラミングの失敗を認識 {#47-diagnosing-tftp-firmware-downloadprogramming-failures}

<!-- Chinese PDF p.29 -->

初期診断:各段階のmd5sumを計算し比較する:

**1.** アップグレードイメージを作成した後
**2.** TFTP 経由でダウンロードした後、ネットワークや DRAM の問題が誤った場合。
**3.** フラッシュをプログラミングした後、オンラインで読み戻し、md5sumを計算します。 ミスマッチはフラッシュの故障を示唆しています。 フラッシュ速度を低下させるか、単一のライン転送に切り替えて調査します。
**4.** マスクROMを入力し、画像を読み込み、md5sumを計算します。オンラインの読み戻り結果と比較します。

フラッシュが最初に疑われる場合:

<!-- Chinese PDF p.30 -->

速度を低下させるか、または単一のラインの助けを使用していれば、信号の質およびフラッシュ供給の安定性を測定し、ハードウェアを調節し、デフォルト設定が働くかどうかを確認します。それが助けないなら、RKの貯蔵ソフトウェア エンジニアに相談して下さい。

<!-- Chinese PDF p.30 -->

### 4.8 UボットMTD 対 mtd_block インターフェイス {#48-u-boot-mtd-versus-mtd_block-interfaces}

<!-- Chinese PDF p.30 -->

![4.8 UボットMTD対mtd_blockインターフェイス:中国元の図、30ページ](/assets/localized/figures/en/e198efb8bae5d31e1463.webp)

*4.8 U-Boot MTD 対 mtd_block インターフェイス: 中国の元の図、ページ 30*

<!-- Chinese PDF p.30 -->

プログラム/消去の粒度不一致:NORとNANDは異なる最小消去とプログラム単位を持っています。 書き込み 256B NOR 4Kセクター内の領域は4Kを消去する必要がありますので、他の(4KB - 256B)バイトは、事前に保存され、復元する必要があります。

MTD 対パス ブロック インターフェイス:

- 上位層がプログラム/消去操作を管理する必要があります。
- ブロックインターフェイスは、最小限の論理読み取り/書き込みセクターを抽象化します。1つのセクターにアクセスしても、内部で処理される粒度ミスマッチが理由で、他のセクターには影響しません。
- Linux mtdblock は 512B 論理部門を暴露し、プログラム/消去関係を維持します。これにより、512B 部門が誤ったマッチを処理することができます。

RK SDK U-Boot は、Linux に基づく対応するロジックを実装しています。

<!-- Chinese PDF p.30 -->

### 4.9 高温でのフラッシュストレス障害 {#49-flash-stress-failures-at-low-temperature}

<!-- Chinese PDF p.30 -->

VCCIO Flash sel プルアップ/プルダウンレベルが低温で異常かどうかを最初に測定します。

<!-- Chinese PDF p.30 -->

### 4.10 事故のマスクローム ブットン接触は移動を中断します {#410-accidental-maskrom-button-contact-disrupts-transfers}

<!-- Chinese PDF p.30 -->

触っても、触れないマスクボタンを配置するので、誤った操作はデータ転送を中断しません。

<!-- Chinese PDF p.30 -->

## 5. .. フラッシュ制御回路の問題 {#5-flash-controller-issues}

<!-- Chinese PDF p.30 -->

### 5.1 FSPIクロックデューティサイクルが50%ではありません {#51-fspi-clock-duty-cycle-is-not-50}

<!-- Chinese PDF p.30 -->

出力クロックは、クロックツリー内の特定のPLLから分かれます。オッズ部は、50%のデューティサイクルを生成せず、周辺機器のタイミングをマージンさせます。また、分割は50%のデューティーサイクルを生成します。

<!-- Chinese PDF p.31 -->

### 5.2 FSPIは汎用SPIではありません。SPIメモリのみがサポートされています。 {#52-fspi-is-not-general-purpose-spi-only-spi-memory-is-supported}

<!-- Chinese PDF p.31 -->

FSPI(旧SFC)は、SPIメモリのタイミングだけをサポート:cmd + addr (オプション) + dummy (オプション) + data (オプション)。特に、CSアサーション直後に入力を開始することもサポートしていません。慎重にタイミングを確認してください。FPGAなどの外部周辺機器については、プロトコルがこれらの要件に適合しているかどうかを評価します。カーネルドライバ参照:spi-rockchip-sfc.c。

<!-- Chinese PDF p.31 -->

### 5.3 FSPI 設定/保持タイミングは測定されません {#53-fspi-setuphold-timing-is-not-measured}

<!-- Chinese PDF p.31 -->

FSPI は、デフォルトで U-Boot とカーネルで 4 行の転送を読み込みます。 設定されたレートが同一の場合、ホストの読み取りサンプリング設定/ホールド要件は理論的に同じです。

背景:

<!-- Chinese PDF p.31 -->

**1.** FSPI 読み取りサンプリングの基本。FSPI は SPI モード 0 を使用します。CPOL クロックアイドル、CPHA は最初のエッジでサンプリングします。スサンプリングを読んで、ハーフサイクルで、落下エッジにシフトします。

<!-- Chinese PDF p.31 -->

![5.3 FSPI の設定/ホールドタイミングは測定されません。中国元の図、31ページ](/docs/rockchip-storage-faq/assets/cn-p031-figure-01.webp)

※5.3 FSPI 設定/ホールドタイミングは測定されません。中国オリジナルフィギュア、31ページ*

<!-- Chinese PDF p.31 -->

**2.** DLL(遅延ライン)要件。FSPIタイミング制約からI/O遅延を結合し、ほとんどのデバイスの出力遅延は余白の設定/ホールド時間を残します。そのため、最適なサンプリングマージンを見つけるために遅延線が追加されます。

<!-- Chinese PDF p.31 -->

**3.** DLL特性。 RK FSPIは、読み取りサンプリング遅延ラインをサポートしています。 その遅延はチップ内で追加され、I/Oで測定することはできません。 DLLはPVTおよび製造プロセスの影響を受けています。 遅延は一定でもフェーズロックされた遅延ではありません。 上記の落下エッジサンプリングに優先されます。 したがって、正確なDLL遅延は計算できませんし、外部信号では表示されません。

<!-- Chinese PDF p.31 -->

**4.** DLLソフトウェアポリシー。 I/Oレートが50MHzを超えるとDLLを有効にします。 各ソフトウェアステージは、フラッシュIDを比較することでそれをチューニングします。

概要: RK-host FSPI は、ほとんどの FSPI I/O クロックが 50MHz を上回るので、セットアップ/ホールドを読み取った設定/ホールドは測定されません。実際の内部サンプリングタイミングが外部に測定できない DLL を使用する。 50MHz の下、基本的な FSPI サンプリング スキームは、かなりのマージンを持っています。

<!-- Chinese PDF p.32 -->

### 5.4 異なるデバイスを接続するFSPIチップは2つ選択できますか? {#54-can-two-fspi-chip-selects-connect-different-devices}

<!-- Chinese PDF p.32 -->

チップがFSPI CS1N I/Oの拡張機能を提供している場合、IPは理論的に2つのチップが選択するサポートを行います。CS0Nデバイスのみがブートデベロッスです。2つのデバイスは多くのI / Oを共有しているため、動作速度に影響を及ぼす可能性があります。完全なハードウェア/ソフトウェア評価を実行してください。

<!-- Chinese PDF p.32 -->

## 6. .. ナンディの問題 {#6-nand-issues}

<!-- Chinese PDF p.32 -->

### 6.1 PX30 NANDをrkflashに変更 {#61-changing-px30-nand-to-rkflash}

<!-- Chinese PDF p.32 -->

ストレージの章を参照してください。 Rockchip_Developer_Guide_UBoot_Nextdev_CN のための rk_nand/rk_flash. rk_nand 主に大容量MCL/TLC NANDをサーブ; rk_flash SLC NAND を 提供する。 PX30 SDKは、一般的に大容量NANDファームウェアを提供しているため、SLC NANDへの切り替えにはドライバーの変更が必要です。 主な変更:

<!-- Chinese PDF p.32 -->

**1.** rkbinでは、RKBOOT/PX30MINIALL_SLC.iniでパッケージされているLoaderファームウェアを使用します。

<!-- Chinese PDF p.32 -->

**2.** U-Bootでは、Rockchip_Developer_Guide_UBoot_Nextdev_CNのストレージチャプターに従い、RKFLASHでRKNANDドライバを交換します。

<!-- Chinese PDF p.32 -->

**3.** カーネルと同様に、RK_NANDをRK_FLASHに変更し、DTSでnandc0を有効にします。

問題の可能性 — Q1: U-Boot は正常に起動できません。 A1: ストレージドライバまたは DTS が正しく設定されていない場合があります。次のコマンドを使用して、次のコマンドでチェックします。

<!-- Chinese PDF p.32 -->

```text
=> dm tree
...
# 正常设备应有以下类似打印
rksfc [ + ] rksfc |-- sfc@ff4c0000 **
blk [ + ] rkflash_blk | |-- sfc@ff4c0000.spinand.blk
blk [ ] rkflash_blk | `-- sfc@ff4c0000.spinor.blk
```

<!-- Chinese PDF p.32 -->

### 6.2 カスタムNANDのルールは、U-Bootで読み書きします {#62-rules-for-custom-nand-readswrites-in-u-boot}

<!-- Chinese PDF p.32 -->

不法な消去/書き込み操作の場合、MTDを直接呼び出してもOKです。 一部の顧客は、U-Boot内のデータをファイルシステムなしで生のパーティションに頻繁にログアウトし、ベンダーのパーティションを使用する必要はありません。 着脱/書き込みを場所からNANDを削減するには、専用のパーティションを追加し、ベンダーのパーティションのように読み書きを実行します。 参照: arch/arm/mach-rockchip/vendor.c、インターフェイスmtd_vendor_storage_initおよびmtd_vendor_write。

ベンダー分割実装:

<!-- Chinese PDF p.33 -->

初期化は vnvm を検出し、ベンダーのインターフェイスを提示する場合に登録します。 2 つのコピーは毎回書かれています。 書き込みはページ一直線で、ブロックの最初のページで開始され、消去はブロック全体をカバーしています。

<!-- Chinese PDF p.33 -->

### 6.3 NAND SFTL 空間割り当て {#63-nand-sftl-space-allocation}

<!-- Chinese PDF p.33 -->

| 装置容量 | idblock の | ユーザーデータ | データの保存 | sysブロック | オーバーヘッド |
| --- | --- | --- | --- | --- | --- |
| 128MB | 2MB | 107MB | 11MB | 8MB | 14.8% |
| 256MB | 2MB | 218MB | 24MB | 12MB | 14% |
| 512MB | 2MB | 464MB | 31MB | I5MB | 9% |

<!-- Chinese PDF p.33 -->

11M領域は、読み取り/書き込み効率を向上させるためにフラッシュデータ交換に使用されます。 sysブロックはFTLに専念しています。

<!-- Chinese PDF p.33 -->

### 6.4 別の NAND イメージを 1 つのプログラミング操作に結合しません {#64-do-not-combine-separate-nand-images-into-one-programming-operation}

<!-- Chinese PDF p.33 -->

プログラマは、ランタイムの悪いブロック管理がパーティションローカルであり、プリプログラミングがそれにマッチする必要があるため、最終的には分割プログラムを個別にサポートしなければなりません。一部のプログラマは、カスタムまたはオープンソースのall_in_oneパッケージをサポートしています:別の画像がまとめられています。分割メタデータでは、プログラマは特別なメタデータを解析し、パッケージ化し、プログラムの分割を個別に解析します。プログラマーメーカーからデモを入手するか、または1つを開発します。 RKは1つのオールインワンフォーマットを分析しました。 SPI4D ドキュメント Nprogramer 20_programer を参照してください。

<!-- Chinese PDF p.33 -->

### 6.5 オープンソースのNANDにおけるBad-block-table管理 {#65-bad-block-table-management-in-open-source-nand}

<!-- Chinese PDF p.33 -->

悪いブロックテーブルの要件:ほぼすべてのNAND操作は、フラッシュブロックが悪いかどうかを把握しなければなりません。キャッシュなしで、すべてのクエリは、フラッシュページから悪いブロックマーカーを再読み込みし、I / O時間を費やします。新しい悪いブロックマーカーは、ブロックが不安定になると常に確実に書かれていません。

MTD は、最初の I/O デリブされた結果が悪いブロックテーブルでキャッシュされます。繰り返しクエリは、そのキャッシュを使用します。再ビルドを再起動すると、テーブルも非揮発ストレージに保存されるはずです。キャッシュリファレンス: drivers/mtd/nand/bbt.c.

SLC NAND BBT フラッシュ:オープンソースのSLC NANDフレームワークは、既存の悪質な悪いブロックテーブル管理を統合し、不正ブロック情報の一元化および更新を既に統合しています。

<!-- Chinese PDF p.34 -->

フラッシュのSPI NAND BBT:ソースに記載されているオープンソースフレームワークは、永続的なSPI NAND悪いブロック管理を提供していません。 RK は、デフォルトで有効化されている独自のサポートを提供します。 コード — U ボット:

<!-- Chinese PDF p.34 -->

```text
drivers/mtd/nand/bbt.c
```

<!-- Chinese PDF p.34 -->

カーネル:

<!-- Chinese PDF p.34 -->

```text
drivers/rkflash/sfc_nand_mtd_bbt.c
```

<!-- Chinese PDF p.34 -->

特性:

<!-- Chinese PDF p.34 -->

**1.** drivers/mtd/nand/bbt.cの既存のbbt.cacheメカニズムを統合します。

<!-- Chinese PDF p.34 -->

**2.** 候補者の悪いブロックテーブルストレージとして、最後の4つのNANDブロックを準備し、それに応じて最終的なパーティションを調整します。

<!-- Chinese PDF p.34 -->

**3.** 第一次電源オンでU-Bootのテーブルを発生させます。

<!-- Chinese PDF p.34 -->

**4.** 毎回2つのコピーを書いてください。

<!-- Chinese PDF p.34 -->

**5.** ソースは、U-Bootの悪いブロック管理は、このコンテキストでは、実際のmutex /増殖がないため、デッドロックを関与しません。

<!-- Chinese PDF p.34 -->

## 7. . パラレルSLC NANDの問題 {#7-parallel-slc-nand-issues}

<!-- Chinese PDF p.34 -->

### 7.1 PX30 SLC NAND IDBイメージの作成 {#71-creating-px30-slc-nand-idb-images}

<!-- Chinese PDF p.34 -->

異なる画像は、異なる作成方法を必要とします。

<!-- Chinese PDF p.34 -->

**1.** IDB: フラッシュブロック0で始まるプログラマーによってOOBとイメージをエクスポートします。長さは普通2つのフラッシュブロックです。

<!-- Chinese PDF p.34 -->

**2.** その他の画像:リンクリストのアレンジを変更するには、-l で programmer_image_tool を使用します。

<!-- Chinese PDF p.34 -->

PX30 IDBプログラマーイメージは、古いプラットフォームがSLC NAND IDB領域に1つのフラッシュ情報ページと特別なECCを追加しているため、別々に作成されます。 programmer_image_toolはこれを実装していません。 新規プラットフォームにはそのようなフラッシュ情報ページはありません。 フォーマットは互換性がありません。

<!-- Chinese PDF p.34 -->

### 7.2 製造業者の分析は多くの連続した悪い SLC NAND のブロックを報告します {#72-manufacturer-analysis-reports-many-consecutive-bad-slc-nand-blocks}

<!-- Chinese PDF p.34 -->

SLC NANDデバイスを削除し、プログラマーまたは他のツールでそれを確認した後、顧客は、RKが多くの悪いブロックマークを作成したことが結論付けられるかもしれません。 ソースは、この結論が間違っていると述べています:RK FTLは、悪ブロックテーブルを使用し、使用済みのブロック内のビットバイト0は通常の悪いブロックマーカーとして解釈できません。 削除されたデバイスのサードパーティの検査は、したがって、決定的ではありません。 場合によって実際の故障ケースを分析します。

<!-- Chinese PDF p.35 -->

### 7.3 SLC NANDプログラマはマスターデバイスイメージをサポートしていません {#73-slc-nand-programmer-does-not-support-master-device-images}

<!-- Chinese PDF p.35 -->

「画像」には、データのみが含まれます。

<!-- Chinese PDF p.35 -->

**1.** SPI NANDはデバイス側ECCに依存しているため、プログラムされたイメージにはデータのみが含まれており、ECCはデバイスによって提供されます。

<!-- Chinese PDF p.35 -->

**2.** SLC NANDは、ECC保護用のホスト生成BCHに依存しています。 RK BCHがページ、データ、OOB(メタデータとBCHコード)を処理した後に、次のように保存されます。

<!-- Chinese PDF p.35 -->

![7.3 SLC NANDプログラマは、マスターデバイスイメージをサポートしていません:中国オリジナルの図、ページ35](/docs/rockchip-storage-faq/assets/cn-p035-figure-01.webp)

※7.3 SLC NANDプログラマは、中国語オリジナル図、35ページ※のマスターデバイス画像に対応していません。

<!-- Chinese PDF p.35 -->

再レイアウト:通常のデータ+ OOBの配置は、データ+ OOB +データ+ OOB ...になります。元の最初のOOBバイトの悪いブロックマーカーの場所は、データ内部に落ちます。プログラミング後、SLC NANDはメーカーのデフォルトで最初に-OOBバイトのマーカールールによって判断できません。RKソフトウェアは、BCHの故障を確認し、その後、悪いブロックマーカーの最初OOBバイトをチェックすることによって悪いブロックを識別します。その結果、プログラムが正しく読み込まれることはできません。

<!-- Chinese PDF p.35 -->

### 7.4 SLC NANDプログラマーのイメージはデータとOBOBを含んでいます {#74-slc-nand-programmer-images-contain-data-plus-oob}

<!-- Chinese PDF p.35 -->

画像作成時に OOB(メタデータと BCH) を追加。プログラマーイメージを OOB でデータとして構成します。

<!-- Chinese PDF p.36 -->

![7.4 SLC NANDプログラマー画像には、データとOBBが含まれています。中国オリジナルの図、ページ36](/assets/localized/figures/en/04fe51724e6183e4d7bc.webp)

*7.4 SLC NANDプログラマーのイメージはデータとOBBを含んでいます:中国の元の図、ページ36*

<!-- Chinese PDF p.36 -->

### 7.5 SLC NAND SDK の画像は OOB なしでデータを含んでいます {#75-slc-nand-sdk-images-contain-data-without-oob}

<!-- Chinese PDF p.36 -->

コントローラーにより、OOB(メタデータとBCH)が追加され、ユーザプログラムのイメージにはデータのみが含まれます。

<!-- Chinese PDF p.37 -->

![7.5 SLC NAND SDK の画像には、OBA なしでデータが含まれています。中国オリジナルの図、ページ 37](/assets/localized/figures/en/371bfa6a27194ec1ba0f.webp)

※7.5 SLC NAND SDK は、OOB なしのデータが含まれています。中国オリジナル図、37* のページです。

<!-- Chinese PDF p.37 -->

### 7.6 SLC NANDソフトウェアECCレイアウト {#76-slc-nand-software-ecc-layout}

<!-- Chinese PDF p.37 -->

RK 並列 SDK SLC NAND は、16bits/1KB で構成された ECC 用のホスト制御 BCH モジュールを使用します。 レイアウト:

<!-- Chinese PDF p.37 -->

![7.6 SLC NANDソフトウェアECCレイアウト:中国オリジナル図、ページ37](/docs/rockchip-storage-faq/assets/cn-p037-figure-02.webp)

*7.6 SLC NANDソフトウェアECCレイアウト:中国オリジナル図、ページ37*

<!-- Chinese PDF p.37 -->

### 7.7 カーネルの rkflash SLC NAND スループットの最適化 {#77-optimizing-kernel-rkflash-slc-nand-throughput}

<!-- Chinese PDF p.37 -->

CPU スケジュールのトレードオフ:

<!-- Chinese PDF p.37 -->

**1.** ソースのストレージパッチリンクを使用してストレージパッチを更新します。

<!-- Chinese PDF p.37 -->

**2.** drivers/rkflash/nandc.cでは、20〜30〜5〜10のusleep_rangeを変更します。 ソースは、いくつかの転送速度のコストでCPUスレッドスケジューリングを最適化するために睡眠粒度を調整することについて説明します。 逆に、睡眠持続期間の増加は、高いI / Oスループットの下でCPU負荷を軽減します。 これらは、ソースステートメントです。 実際のワークロードを測定した後にのみ調整します。

<!-- Chinese PDF p.37 -->

### 7.8 SPL MTD SLC NANDの読み込み速度を最適化 {#78-optimizing-spl-mtd-slc-nand-read-rates}

<!-- Chinese PDF p.37 -->

背景:PP NANDデバイス仕様が異なりますので、NandCは安定性のために保守的に設定されています。高速を必要とする製品は、適切な最適化を適用することがあります。

<!-- Chinese PDF p.38 -->

パッチ更新/チェック: RV1126 の場合、次の U ボット パッチを追加し、30MHz I/O 用の SPL を再構築し、更新します。

<!-- Chinese PDF p.38 -->

```text
diff --git a/arch/arm/mach-rockchip/rv1126/rv1126.c b/arch/arm/mach-rockchip/rv1126/rv1126.c
index 84df82ab138..e3ae330e413 100644
--- a/arch/arm/mach-rockchip/rv1126/rv1126.c
+++ b/arch/arm/mach-rockchip/rv1126/rv1126.c
@@ -77,6 +77,7 @@ DECLARE_GLOBAL_DATA_PTR;
 #define CRU_CLKSEL_CON50       0x1c8
 #define CRU_CLKSEL_CON51       0x1cc
 #define CRU_CLKSEL_CON54       0x1d8
+#define CRU_CLKSEL_CON59       0x1ec
 #define CRU_CLKSEL_CON61       0x1f4
 #define CRU_CLKSEL_CON63       0x1fc
 #define CRU_CLKSEL_CON65       0x204
@@ -749,6 +750,11 @@ int arch_cpu_init(void)
        udelay(1);
        writel(0x00100000, CRU_BASE + CRU_SOFTRST_CON10);

+#ifdef CONFIG_SPL_BUILD
+       writel(0x00ff004, CRU_BASE + CRU_CLKSEL_CON59);
+       printf("NandC gpll=768,div=(%d+1)\n", readl(CRU_BASE + CRU_CLKSEL_CON59) & 0xff);
+#endif
+
        return 0;
 }
 #endif
diff --git a/drivers/mtd/nand/raw/rockchip_nand_spl.c b/drivers/mtd/nand/raw/rockchip_nand_spl.c
index 6e39287ef39..d6ed7038914 100644
--- a/drivers/mtd/nand/raw/rockchip_nand_spl.c
+++ b/drivers/mtd/nand/raw/rockchip_nand_spl.c
@@ -92,7 +92,7 @@ static u32 nand_block_num;

 static void nandc_init(struct rk_nand *rknand)
 {
-       writel(0x1081, rknand->regs + NANDC_REG_V6_FMWAIT);
+       writel(0x1061, rknand->regs + NANDC_REG_V6_FMWAIT);
 }

 static void rockchip_nand_wait_dev_ready(void __iomem *regs)
```

<!-- Chinese PDF p.38 -->

SPL NandC速度を増加させた後、次をチェックして下さい:

<!-- Chinese PDF p.38 -->

**1.** デバイス仕様に対する信号品質。

<!-- Chinese PDF p.38 -->

**2.** ストレス安定性、リブートテストを繰り返して使用できます。

<!-- Chinese PDF p.38 -->

### 7.9 SLC NANDテールブレイクMTD操作で多くの悪いブロック {#79-too-many-bad-blocks-at-slc-nand-tail-break-mtd-operation}

<!-- Chinese PDF p.38 -->

カーネル 4.19 では、このパッチが適用されることを最初に確認します。

<!-- Chinese PDF p.39 -->

```text
commit e323080273b1e6ad2862158c2c634bf9f36671b2
Author: Jon Lin <jon.lin@rock-chips.com>
Date:   Tue Aug 29 15:56:56 2023 +0800

    mtd: rawnand: rockchip: Modify the judgment of the last page

    Incorrect judgment without affecting bad block judgment logic.

    Change-Id: I123be12cc50e52e6a24c4276a5ac68208239af42
    Signed-off-by: Jon Lin <jon.lin@rock-chips.com>
```

<!-- Chinese PDF p.39 -->

## 8. . SPI NANDのよくある質問 {#8-spi-nand-frequently-asked-questions}

<!-- Chinese PDF p.39 -->

### 8.1 SPI NAND平面選択互換性 {#81-spi-nand-plane-select-compatibility}

<!-- Chinese PDF p.39 -->

問題: RV1126/RV1109は、いくつかの2つの平面SPI NANDデバイスとの互換性の問題を持っています。 IDBはそれらを持ち上げるために減少する必要があります、従って、これらのデバイスは推奨されません。 サポートリストはこれを示しています。

互換性回避策: RK は SPL の設定を削減し、configs/rv1126-spl-spi-nand_defconfig を提供します。 主な除去:

<!-- Chinese PDF p.39 -->

**1.** その他のストレージサポート: 並列NAND、EMMC、SPI NORおよびSDカード。

<!-- Chinese PDF p.39 -->

**2.** GPTサポート

<!-- Chinese PDF p.39 -->

**3.** A/Bの仕切り。 これらの機能が必要な場合は、以下の他の未使用メーカーデバイス定義をプルーンして、部屋を作ろうとします。

<!-- Chinese PDF p.39 -->

```text
CONFIG_MTD_SPI_NAND=y
CONFIG_SPI_NAND_GIGADEVICE=y
CONFIG_SPI_NAND_MACRONIX=y
CONFIG_SPI_NAND_MICRON=y
CONFIG_SPI_NAND_TOSHIBA=y
CONFIG_SPI_NAND_WINBOND=y
CONFIG_SPI_NAND_DOSILICON=y
CONFIG_SPI_NAND_ESMT=y
CONFIG_SPI_NAND_XTX=y
CONFIG_SPI_NAND_HYF=y
CONFIG_SPI_NAND_FMSH=y
CONFIG_SPI_NAND_FORESEE=y
CONFIG_SPI_NAND_BIWIN=y
```

<!-- Chinese PDF p.39 -->

spl.binとddr.binを組み合わせたIDBが合っているかどうかを確認してください。 U-Bootのディレクトリで次のを実行し、ddr.binをターゲットファームウェアに置き換えます。

<!-- Chinese PDF p.40 -->

```text
./tools/mkimage -n rv1126 -T rksd -d ./../rkbin/bin/rv11/rv1126_ddr_924MHz_v1.05.bin:./spl/u-boot-spl.bin rv1126_idb1.bin
```

<!-- Chinese PDF p.40 -->

ソースでこの問題を持っているデバイス:

<!-- Chinese PDF p.40 -->

| デバイスマーキング | ID0 | ID1 |
| --- | --- | --- |
| MT29F2G01ABA, XT26G02E, F50L2G41XA | 2C | 24 |
| DS35Q2GA-IB | E5 | 72 |
| DS35M2GA-IB | E5 | 22 |
| FM25S02A | A1 | E5 |
| DS35Q2GB-IB | E5 | F2 |
| DS35Q4GM | E5 | F4 |

<!-- Chinese PDF p.40 -->

BOOTROMは、これらのデバイスの奇妙な番号ブロック1、3、5でデータをスキャンできません。 ブロックは128KBです。 IDBが128KBを超える場合は、ブロック境界とBOOTROMがすべてのIDBデータを見つけることができないので、読み込みは失敗します。

<!-- Chinese PDF p.40 -->

### 8.2 1.8V SPI NANDの選択 {#82-selecting-18v-spi-nand}

<!-- Chinese PDF p.40 -->

1.8V デバイスはメーカーから一般的に入手可能です。 ソースレポートは 7 人のメーカーのサポートを受け付けています。最新のフラッシュサポートリストに、現在のカウントとして扱うのではなく、相談してください。 ドメイン構成と I/O 供給が正しく切り替えられていると、ストレージドライバは特別な設定なしで 3.3V 操作と互換性があります。

<!-- Chinese PDF p.41 -->

| ソースレコード | メーカー | モデル | 容量(ビット) | 容量(バイト) | 電圧 | インターフェース |
| --- | --- | --- | --- | --- | --- | --- |
| 20230705 | XTX | XT26Q04DWSIGA | 4ギガバイト | 512MB | 1.7V- 1.95V | SPI NAND |
| 20230705 | XTX | XT26Q01DWSIGA | 1ギガバイト | 128MB | 1.7V- 1.95V | SPI NAND |
| 20230705 | XTX | XT26Q02DWSIGA | 2ギガバイト | 256MB | 1.7V- 1.95V | SPI NAND |
| 20230705 | FORESEE | F35UQA002G-WWTの特長 | 2ギガバイト | 256MB | 1.7V- 1.95V | SPI NAND |
| 20230705 | FORESEE | F35UQA001G-WWTの特長 | 1ギガバイト | 128MB | 1.7V- 1.95V | SPI NAND |
| 20230317 | HYF | HYF1GQ4IDACAE | 1ギガバイト | 128MB | 1.70V- 1.98V | SPI NAND |
| 20230317 | HYF | HYF2GQ4IAACAE | 2ギガバイト | 256MB | 1.70V- 1.98V | SPI NAND |
| 20230217 | ドシリコン | DS35M12B-IB | 512MBitsの | 64MB | 1.7V- 1.95V | SPI NAND |
| 20220901 | MXIC | MX35UF1GE4AD- Z4I | 1ギガバイト | 128MB | 1.7V- 1.95V | SPI NAND |
| 20220818 | MXIC | MX35UF4GE4AD- Z4I | 4ギガバイト | 512MB | 1.7V- 1.95V | SPI NAND |
| 20220818 | MXIC | MX35UF2GE4AD- Z4I | 2ギガバイト | 256MB | 1.7V- 1.95V | SPI NAND |
| 20210918 | ギガデバイス | GD5F2GM7REYIGY | 2ギガバイト | 256MB | 1.7V- 2.0V | SPI NAND |
| 20210911 | ドシリコン | DS35M2GA-IBR | 2ギガバイト | 256MB | 1.7V- 2.0V | SPI NAND |
| 20210911 | ドシリコン | DS35M1GA-IBR | 1ギガバイト | 128MB | 1.7V- 1.95V | SPI NAND |
| 20210911 | ドシリコン | DS35M1GB-IB | 1ギガバイト | 128MB | 1.7V- 1.95V | SPI NAND |
| 20210911 | ギガデバイス | GD5F2GQ5REYIG | 2ギガバイト | 256MB | 1.7V- 2.0V | SPI NAND |
| 20210911 | ギガデバイス | GD5F1GQ5REYIG | 1ギガバイト | 128MB | 1.7V- 2.0V | SPI NAND |
| 200701 | ドシリコン | DS35M1GA-IBR | 1ギガバイト | 128MB | 1.65V- 1.95V | SPI NAND |
| 200831 | MXIC | MX35UF1GE4AC- Z4I | 1ギガバイト | 128MB | 1.7V- 1.95V | SPI NAND |
| 200831 | MXIC | MX35UF2GE4AC- Z4I | 2ギガバイト | 256MB | 1.7V- 1.95V | SPI NAND |

<!-- Chinese PDF p.42 -->

### 8.3 HYF1GQ4UTXCAEのパワー損失の問題 {#83-hyf1gq4utxcae-power-loss-issue}

<!-- Chinese PDF p.42 -->

製造業者がHYF1GQ4UTXCAEに失敗したパワー損失のテストを承認しました。このソースは、このデバイスファミリーのHWP_EN調整を上流に欠けることを可能にします。

<!-- Chinese PDF p.42 -->

```text
commit 72986913fc4ba3e0c1c276aa63e2040ff8290201
Author: Jon Lin <jon.lin@rock-chips.com>
Date:   Mon Aug 14 14:52:36 2023 +0800

    mtd: spinand: Enable HWP_EN for skyhigh devices

    HWP_EN must be enabled first before block unlock region is set.

    Change-Id: I6b107d97de48bb2644da865f353d2adace95224e
    Signed-off-by: Jon Lin <jon.lin@rock-chips.com>
```

<!-- Chinese PDF p.42 -->

### 8.4 SPI NAND用のソフトウェアECCの探索 {#84-exploring-software-ecc-for-spi-nand}

<!-- Chinese PDF p.42 -->

ソースは、妥当性検出から補正を区別します。ソフトウェアECCは、ここで少し余分な補正を提供しますが、データ有効性を決定するのに役立つかもしれません。 RKスキーム自体は、デバイス統合ハードウェアECCを使用しています。

SPI NANDは、NANDがビットフリップを経験できるため、ECCを必要とします。ハードウェアECCは通常、デバイスに統合され、ホスト内で時々(ソースはHiSiliconを例として与えます)。 RKは、信頼性が低すぎるため、デフォルトで統合されたハードウェアECCなしでSPI NANDをサポートしていません。

ハードウェアECCが既に存在する場合、ソフトウェアECCは少し修正を加えます。ハードウェアECCの故障は通常、小さなソフトウェアの誤差能力を超えた広範な腐敗を表しています。それはまだ、予期しない電力損失などの例外的なトランスファーパスの問題から無効なデータを検出するかもしれません。このハードウェアECCは報告できません。 UBIFSのようなデータチェック機構は、したがって有用です。

ミスックなどのファイルシステムのないパーティションでは、EPC または別の有効なデータ保護メカニズムを検討して、SPI NAND が極端な条件下で読み書きするのを保護します。

<!-- Chinese PDF p.42 -->

### 8.5 フラッシュに保存されたSPI NAND BBTの保護 {#85-protection-for-spi-nand-bbt-stored-in-flash}

<!-- Chinese PDF p.42 -->

背景: RK SPI NAND SDK は、BBT でフラッシュの悪いブロック情報を保存します。この FAQ の悪いブロックテーブルの要件セクションを参照してください。主に有効な BBT データの終わりに OOB バイトと魔法を使用した初期検証。

<!-- Chinese PDF p.43 -->

パッチバージョン — U ボット:

<!-- Chinese PDF p.43 -->

```text
commit 78cac1dffdc0bd64e47294e41d2432b7760e7186
Author: Jon Lin <jon.lin@rock-chips.com>
Date:   Sun Jun 28 20:13:39 2020 +0800

    mtd: nand: Remove bbt option property if scan fail

    Change-Id: Ifb5b500b6ffee551aea5b6aecea629b3d0ea6207
    Signed-off-by: Jon Lin <jon.lin@rock-chips.com>
```

<!-- Chinese PDF p.43 -->

カーネル:

<!-- Chinese PDF p.43 -->

```text
commit fe246b156492ee509bb1d071c176d324542d3193
Author: Jon Lin <jon.lin@rock-chips.com>
Date:   Thu Dec 17 16:05:27 2020 +0800

    drivers: rkflash: Fixed bbt operation calculation error

    Fixes: 008340a82 ("drivers: rkflash: Change to use the api which the oob area available")
    Change-Id: I140aa76a2acb73271ba04b7060030dc06a2353e6
    Signed-off-by: Jon Lin <jon.lin@rock-chips.com>
```

<!-- Chinese PDF p.43 -->

最適化:BBTロジックが根本原因ではない場合でも、SPI NANDは破壊的にBBTに影響を及ぼす可能性があります。 これらの境界症例に対する保護を追加します。 BBTフレームワーク:

<!-- Chinese PDF p.43 -->

![8.5 フラッシュに保存されているSPI NAND BBTの保護:中国オリジナル図、43ページ](/docs/rockchip-storage-faq/assets/cn-p043-figure-01.webp)

*8.5 フラッシュに保存されているSPI NAND BBTの保護:中国オリジナルフィギュア、43ページ*

<!-- Chinese PDF p.43 -->

追加保護:

<!-- Chinese PDF p.44 -->

- BBT情報を確認するハッシュを追加します。
- format_bbtフルフラッシュスキャン中、悪意のあるブロックを再度チェックします。
- update_bbt では、BBT データの読み込みと検証をします。検証が失敗した場合、冗長情報消去を行います。

U-Boot/kernel の故障検査では、スタートアップ BBT スキャンの失敗をシミュレートします。BBT のフォーマット中にブロックをスキャンしながらエラーが発生し、BBT 書き込み、ハッシュ、読み戻り、読み戻しハッシュの失敗。SPL は BBT をフォーマットできず、破壊的な操作がないので、ソースは欠陥を注入しません。ストレステストの後、BBT はソースに従って、誤った悪いブロック情報なしで正常のままにしました。

最適化パッチ — U ボット:

<!-- Chinese PDF p.44 -->

```text
commit 55ef8700b677919efa06f3bfe1dcab3a4554a92d
Author: Jon Lin <jon.lin@rock-chips.com>
Date:   Sun Sep 24 20:11:20 2023 +0800

    mtd: nand: bbt: Add mechanisms to protect bad block tables

    1.Add hash check
    2.Add anti-shake mechanism to avoid damaging the bad block tables
    3.Add anti-shake mechanism to optimize the reliability of bad block table

    Change-Id: I6ac9554ae0f642d6a89d21a8f79a2a87d607f993
    Signed-off-by: Jon Lin <jon.lin@rock-chips.com>
```

<!-- Chinese PDF p.44 -->

カーネル:

<!-- Chinese PDF p.44 -->

```text
commit cc1f433fb9ade372b06e9d62651ed8d719aaac94
Author: Jon Lin <jon.lin@rock-chips.com>
Date:   Sun Sep 24 20:24:00 2023 +0800

    drivers: rkflash: Add mechanisms to protect bad block tables

    1.Add hash check
    2.Add anti-shake mechanism to avoid damaging the bad block tables
    3.Add anti-shake mechanism to optimize the reliability of bad block table

    Change-Id: I888ceba54e5bbc55283850316e27560c484a9cf5
    Signed-off-by: Jon Lin <jon.lin@rock-chips.com>
```

<!-- Chinese PDF p.44 -->

### 8.6 SPI NANDプログラマはマスターをサポートしているが、フルイメージエクスポートではない {#86-spi-nand-programmer-supports-masters-but-not-a-full-image-export}

<!-- Chinese PDF p.44 -->

ソースは、マスターデバイスではなくRK programmer_image_toolでプログラマーイメージを作成することを推奨します。 その見出しはマスターがサポートされていますが、ボディは、Linux MTD / ABIFSはパーティションによって悪いブロックを管理しているため、完全なSPI NANDマスターイメージをエクスポートを拒否します。 この見出し/ 検証のために競合を保存します。

<!-- Chinese PDF p.45 -->

例: パーティション A は 8MB で、128KB の悪いブロックが 1 つ含まれています。B は 8MB です。7MB のイメージと 7MB B イメージをプログラムします。 組み合わせた画像が7MB_A + 1MBパディング+ 7MB_Bの場合、プログラミング中に悪いブロックをスキップすると、8MB + 128KBでAデータとBデータが有効になります。ソフトウェアは8MBでBを定義し、そこにロードが開始されますので、画像は誤順に表示されます。

正しい方法:プログラム Aは、8MBで別々にアドレス0とBで区切って、各パーティションの開始からスキップ・バッド・ブロックの動作を書き込みます。ソフトウェアは、パーティションの開始から同じスキップ・バッド・ブロック戦略で各パーティションイメージを読みます。プログラミングと読み続けて同意します。

<!-- Chinese PDF p.45 -->

### 8.7 SPI NAND SDK の画像には、OOB なしでデータが含まれている {#87-spi-nand-sdk-images-contain-data-without-oob}

<!-- Chinese PDF p.45 -->

理由:SPIフラッシュコントローラーは、統合ECCがないため、デバイス側のECCに依存します。

<!-- Chinese PDF p.45 -->

![8.7 SPI NAND SDK の画像には、OBA なしでデータが含まれています。中国オリジナルの図、45 ページ](/assets/localized/figures/en/4c460ba5971c7f506519.webp)

※8.7 SPI NAND SDK は、OOB なしのデータが含まれています。中国オリジナル図、45* のページです。

<!-- Chinese PDF p.46 -->

### 8.8 カーネルの rkflash SPI NAND スループットを最適化 {#88-optimizing-kernel-rkflash-spi-nand-throughput}

<!-- Chinese PDF p.46 -->

大きい I/O 転送は確かに高い CPU の負荷を作り出すことができます。あるフラッシュ速度を犠牲にすることは CPU のスケジューリングを改善できます。

<!-- Chinese PDF p.46 -->

```text
diff --git a/drivers/rkflash/sfc_nand.c b/drivers/rkflash/sfc_nand.c
index 0bc1c6b43fd7..ca190c115ad3 100644
--- a/drivers/rkflash/sfc_nand.c
+++ b/drivers/rkflash/sfc_nand.c
@@ -274,7 +274,7 @@ static int sfc_nand_wait_busy(u8 *data, int timeout)

        *data = 0;

-       for (i = 0; i < timeout; i++) {
+       for (i = 0; i < timeout; i+= 20) {
                ret = sfc_nand_read_feature(0xC0, &status);

                if (ret != SFC_OK)
@@ -285,7 +285,7 @@ static int sfc_nand_wait_busy(u8 *data, int timeout)
                if (!(status & (1 << 0)))
                        return SFC_OK;

-               sfc_delay(1);
+               usleep_range(20, 30);
        }

        return SFC_NAND_WAIT_TIME_OUT;
```

<!-- Chinese PDF p.46 -->

### 8.9 カーネル MTD SPI NAND デバイスと悪いブロック情報 {#89-kernel-mtd-spi-nand-device-and-bad-block-information}

<!-- Chinese PDF p.46 -->

悪いブロック情報:

<!-- Chinese PDF p.46 -->

```text
cat /sys/devices/virtual/mtd/mtd5/bad_blocks
```

<!-- Chinese PDF p.46 -->

その他の情報:

<!-- Chinese PDF p.46 -->

```text
# ls /sys/devices/virtual/mtd/mtd4/
bad_blocks         ecc_step_size      numeraseregions    subsystem/
bbt_blocks         ecc_strength       offset             type
bitflip_threshold  erasesize          oobsize            uevent
corrected_bits     flags              power/             writesize
dev                mtdblock4/         size
ecc_failures       name               subpagesize
```

<!-- Chinese PDF p.46 -->

### 8.10 カーネルMTD SPI NAND書き込み障害 {#810-kernel-mtd-spi-nand-write-failure}

<!-- Chinese PDF p.46 -->

デバイスがこれらのソースリストされたモデルの1つであるかどうかを確認してください。

- S35ML01G3, ANV1GCP0CLG, HYF1GQ4UTXCAE, YX25G1E.
- S35ML02G3, ANV2GCP0CLG, HYF2GQ4UTXCAE, YX25G2E.

抽出中に2つのソースコードが結合され、モデル名は変更されません。

<!-- Chinese PDF p.47 -->

これらの装置は、84h コマンドで互換性の問題があります。パッチが追加され、メーカーは文書を修正するように求められました。

<!-- Chinese PDF p.47 -->

```text
commit 328145662f6d6154fbf4329a0d53f9c152673648
Author: Jon Lin <jon.lin@rock-chips.com>
Date:   Fri Jul 7 12:06:40 2023 +0800

    mtd: spinand: skyhigh: The vendor requires the devices to be patched

    1.Double OIP=0 after page 13H
    2.The nand flash does not support 84H and 34H command

    Change-Id: Ie805f42a36e1a864115988087bdc43592cc94ded
    Signed-off-by: Jon Lin <jon.lin@rock-chips.com>
```

<!-- Chinese PDF p.47 -->

### 8.11 MTD SPI NANDとEMMCの両方の自動ルートマウント {#811-automatic-root-mount-for-both-mtd-spi-nand-and-emmc}

<!-- Chinese PDF p.47 -->

デフォルトSDKはこれをサポートしていません。EMMCとSPI NANDの両方をサポートするには、U-Bootのストレージタイプを検出し、カーネルbootargsを介して対応するルートパラメータを渡します。

<!-- Chinese PDF p.47 -->

### 8.12 4KページSPI NAND IDB画像でENVパーティションのアップグレード {#812-env-partition-upgrades-with-4k-page-spi-nand-idb-images}

<!-- Chinese PDF p.47 -->

4KBのページを持つデバイスでは、この特別なコマンドでidblockアップグレードイメージを生成します。

<!-- Chinese PDF p.47 -->

```text
./tools/programmer_image_tool -i rv1106_download_v1.14.108.bin -b 128 -p 4 -2 -t spinand -o ./
```

<!-- Chinese PDF p.47 -->

出力: idblock.img。ソースで説明した最新のSDKは、デフォルトでこのイメージを生成します。

<!-- Chinese PDF p.47 -->

### 8.13 SPI NAND の高速ブートは、カーネル BBT を構築しません {#813-spi-nand-fast-boot-does-not-build-kernel-bbt}

<!-- Chinese PDF p.47 -->

SPI NAND の読み込み速度の問題/最適化: 高速ブート SPL パスは U ボットをバイパスし、カーネルの悪いブロックテーブルの作成は非互換性または不在です。パッチを参照してください。

<!-- Chinese PDF p.47 -->

```text
commit c7270465b2a699211dfd8ad3c2f882f22247c40c
Author: Jon Lin <jon.lin@rock-chips.com>
Date:   Thu Dec 17 16:05:27 2020 +0800

    drivers: rkflash: Fixed bbt operation calculation error

    Fixes: 008340a82 ("drivers: rkflash: Change to use the api which the oob area available")
    Change-Id: I140aa76a2acb73271ba04b7060030dc06a2353e6
    Signed-off-by: Jon Lin <jon.lin@rock-chips.com>
```

<!-- Chinese PDF p.48 -->

### 8.14 カスタムMTDアップグレードは、悪いブロックを含むパーティションに失敗します {#814-custom-mtd-upgrade-fails-for-a-partition-containing-bad-blocks}

<!-- Chinese PDF p.48 -->

原因:ランダムオフセットはパーティション内で書き込みます。例えば、512Kピースでnandwriteを使用して大まか2M画像を書き、512Kで次のオフセットを増やします。悪いブロックを割り当てると、U-Boot MTDが失敗する可能性があります。1つの操作で画像を書き込み、または独自の不正ブロック管理を実行します。

なぜ: パーティションの開始に整列した 1 つの操作として実行されていない書き込みは、スキップされたブロックのアカウントに失敗するかもしれません。 8 が悪い場合は、7_8 を実際に書きます。 後で 9 を書きます。 繰り返したプログラミングと ECC の失敗を引き起こして、そのデータを読み戻したときに 9 を書きます。

<!-- Chinese PDF p.48 -->

### 8.15 連続的な踏面 SPI NAND サポートおよび速いブートの適応 {#815-continuous-read-spi-nand-support-and-fast-boot-adaptation}

<!-- Chinese PDF p.48 -->

#### 8.15.1 導入 {#8151-introduction}

<!-- Chinese PDF p.48 -->

ウィンボンド(ソースに一度「Winbound」を綴った)は、選択したデバイスに特別なSPI NAND高速ローディングを提供します。 W25N01GVは、クロックが続行しながら、設定された領域の悪いブロックフリーで継続的なページ境界を読み取り、104MHz SDRの連続読み取りクロックと52MB /秒のSDRスループットを解除するために、悪いブロックの交換をサポートしています。

Winbond W25N01X CONT_READの高速ブート方式は、このデバイス機能を使用して、ROMのロードを加速し、SPLの読み込みを加速し、FSPI DMAを使用してバックグラウンドで選択したSPLファームウェアを非同期的に負荷します。 これらは、ソース機能と速度であり、ArmSoMのテスト結果ではありません。

<!-- Chinese PDF p.48 -->

#### 8.15.2 構成 {#8152-configuration}

<!-- Chinese PDF p.48 -->

RV1103B rkbin INI 例:RV1103BMINIALL_SPI_NAND_W25N01XX_TB.ini.

U ボット構成:

<!-- Chinese PDF p.48 -->

```text
CONFIG_SPI_NAND_WINBOND_CONT_READ
```

<!-- Chinese PDF p.48 -->

## 9. . SPI NORの問題 {#9-spi-nor-issues}

<!-- Chinese PDF p.49 -->

### 9.1 1.8V SPI NOR 256Mbit 以上を選択する {#91-selecting-18v-spi-nor-of-256mbits-or-more}

<!-- Chinese PDF p.49 -->

ソースリストされた装置:

- MX25U25645GZ4I-00:256MBits、32MB。
- MX25U51245GZ4I00:512Mbit、64MB。
- GD25LQ256CW1G:256MBits、32MB。
- W25Q256JWEQ:256MBits、32MB。
- XTX XT25W512BSFHGU: 512Mbit、1.06–3.6V、ソースで検証されていない。
- Dosilicon DS25M4BA-1AIB1:256Mb、妥協しない。
- Dosilicon DS25M4BA-1AIB4:256Mb、妥協しない。

部品が製品の要件を満たしているこれらのメーカーに相談してください。 RK の部分については検証を行いません。最新のフラッシュサポートリストを使用して、サポートされているデバイスを判断します。上記のリストは ArmSoM の資格ではありません。

<!-- Chinese PDF p.49 -->

### 9.2 rkflash SPI NOR とカーネル4.4 以前のオープンソース MTD を mac で 4.4 以上 {#92-rkflash-spi-nor-versus-open-source-mtd-in-kernel-44-and-earlier}

<!-- Chinese PDF p.49 -->

古いカーネルのオープンソースフレームワークは、比較的少ないデバイスをサポートし、古いMTDアーキテクチャを使用するため、RKはそれらを適応しなかった。 rkflashソリューションは、より多くのSPIフラッシュデバイスのサポートを実装しています。

<!-- Chinese PDF p.49 -->

### 9.3 SPI NOR MTD sf コマンドと U ボット インターフェイス {#93-spi-nor-mtd-sf-commands-and-u-boot-interfaces}

<!-- Chinese PDF p.49 -->

RK SDK U-BootはDM_SPI_FLASHを使用します。spi_flash.hのインタフェースには、初期化のためのspi_find_bus_and_csとspi_flash_probe_bus_csが含まれ、spi_flash_readと関連する読み取り/書き込み機能があります。使用に関しては、cmd/sf.cとU-Bootコマンドcmd_sfを参照してください。

RV1106の例パッチ:

<!-- Chinese PDF p.49 -->

```text
diff --git a/arch/arm/dts/rv1106-u-boot.dtsi b/arch/arm/dts/rv1106-u-boot.dtsi
index b0632e9ce9..03bc933125 100644
--- a/arch/arm/dts/rv1106-u-boot.dtsi
+++ b/arch/arm/dts/rv1106-u-boot.dtsi
@@ -167,6 +167,7 @@
                spi-tx-bus-width = <1>;
                spi-rx-bus-width = <4>;
                spi-max-frequency = <80000000>;
+               status = "disabled";
        };

        spi_nor: flash@1 {
diff --git a/configs/rv1106_defconfig b/configs/rv1106_defconfig
index 9b20bcfb65..b1f3933a11 100644
--- a/configs/rv1106_defconfig
+++ b/configs/rv1106_defconfig
@@ -148,3 +148,4 @@ CONFIG_SPL_LZMA=y
 CONFIG_SPL_GZIP=y
 CONFIG_ERRNO_STR=y
 # CONFIG_EFI_LOADER is not set
+CONFIG_CMD_SF=y
```

<!-- Chinese PDF p.50 -->

コマンド:

<!-- Chinese PDF p.50 -->

```text
=> sf probe 2:0 10000000 3
SF: Detected sfc_nor with page size 256 Bytes, erase size 4 KiB, total 16 MiB

=> sf read 0x400000 0x200 0x200
device 0 offset 0x200, size 0x200
SF: 512 bytes @ 0x200 Read: OK
```

<!-- Chinese PDF p.50 -->

### 9.4 SPI NOR MTD mtdparts 登録は遅い {#94-spi-nor-mtd-mtdparts-registration-is-slow}

<!-- Chinese PDF p.50 -->

MTDパーティションはMTDデバイスです。 mtdblock を有効化することで、ブロックデバイスを新規登録し、登録時間を増やすことができます。 add_mtd_device のソース例:

- device_register: 0.15ms.
- mtd_nvmem_add: 0.08ms.
- device_create: 0.12ms.
- mtdpstore_notify_add: 0.5ms.

<!-- Chinese PDF p.50 -->

### 9.5 SPI NOR MTD 消去/書き込みは U ボットで遅くなります {#95-spi-nor-mtd-erasewrite-is-slow-in-u-boot}

<!-- Chinese PDF p.50 -->

U-BootでJFFS2が使用されていない場合は、SPI_FLASH_USE_4K_SECTORSを削除し、64KB-整列消去を使用します。

<!-- Chinese PDF p.50 -->

### 9.6 シングルライン対4線 SPI NOR 性能 {#96-single-line-versus-four-line-spi-nor-performance}

<!-- Chinese PDF p.50 -->

試験環境:80MHz I/Oの時計。

<!-- Chinese PDF p.50 -->

|   |   |   |   |
| --- | --- | --- | --- |
| I/O の使用 | io0~3双方向性 | io0~1の二方向 | io0 が受け取る、io1 は送信します |
| ファイルシステム読み込み | 35MB/s | 19MB/s | 11MB/s |
| ファイルシステム消去/書き込み | 150KB/s | 150KB/s | 150KB/s |

<!-- Chinese PDF p.50 -->

「単行」SPIフラッシュは文字通り1体のみが関与するわけではありません。一方向の移動を記述します。

<!-- Chinese PDF p.51 -->

### 9.7 SPI NOR ストレス障害率が高い {#97-spi-nor-stress-failures-at-higher-rates}

<!-- Chinese PDF p.51 -->

104MHzで評価される例のデバイス:83MHzに制限されている特性があり、80MHzではテストが不安定でした。

目標:80MHz I/Oでストレステストを渡す。 カーネルステージのキーを1つ測定し、カーネルステージのシグナルを1つ目で測定します。 カーネルステージのシグナルは、それぞれ異なるクラスで、 d0、d1、cs を計測し、 同様に、 明確な信号品質の問題をチェックします。 どれも現れないと:

- Aをテストして下さい:疑惑装置を60MHzに減らし、高温自動再起動の圧力テストを実行して下さい。
- Bをテストして下さい:別の製造業者の同じような評価された100MHz装置を選び、板質のための制御として自動再起動テストを実行して下さい。

通訳:

- AとBの両方が失敗します。ボードのハードウェアはSPI NOR速度を制限する可能性が高いため、さらに信号を調べます。
- デフォルトでは 80MHz が失敗する間に、パスは両方: ソースは元のデバイスに対する過度な評価を疑います。
- 失敗とBパス: Aを40MHzに減らし、続行します。 40MHzが通過すると、ソースは厳しい監督評価や不適合性を疑います。

結果に従って続けてください。デバイスが受容可能で選択されている場合、60MHzが製品要件を満たしているかどうかを評価します。これらは、ソースから診断仮説であり、メーカーの品質判断を検証しません。

<!-- Chinese PDF p.51 -->

### 9.8 SPI NOR AUTO_MERGE {#98-spi-nor-auto_merge}

<!-- Chinese PDF p.51 -->

#### 9.8.1 導入 {#981-introduction}

<!-- Chinese PDF p.51 -->

ソースは、16MB SPI NORデバイスが1つの32MBデバイスよりも大幅に削減する2つの市場状況を説明します。 AUTO_MERGEは、2つのSPI デバイスを1つの大きな論理デバイスに組み合わせて、デプロイ、開発、メンテナンスを簡素化します。

- デバイスツリーは、NORデバイスを1つ定義します。
- フレームワークは、AUTO_MERGE NORデバイスを2つのサブデバイスでスキャンします。
- ユーザスペースは、NORデバイスを1つ表示します。

価格比較は、現在の引用語句ではなく、歴史上のソースのコンテキストです。

<!-- Chinese PDF p.52 -->

#### 9.8.2 制限 {#982-restrictions}

<!-- Chinese PDF p.52 -->

制限事項:

- AUTO_MERGEは2つの同一のSPI NOR装置だけを結合し、同じようなPCBのルーティング/レイアウトを要求します。
- SPI NOR は 1 つのサポートされますが、CS1N GPIO ピンは検出の間に信号をまだ出力します。
- SPL FSPI DMA非同期背景読み込み領域は、物理NORデバイス境界を横断してはならない;例えば、高速ブートラムディスクはDTSでプリロードを使用する。
- オープンソースの usbplug は再構築できますが、USB ダウンロードのみをサポートしています。UART ダウンロードでは、統合器によってパッケージ化されたクローズドソース download_xxxcs1.bin と usbplug_xxxcs1.bin を使用します。

<!-- Chinese PDF p.52 -->

#### 9.8.3 構成 {#983-configuration}

<!-- Chinese PDF p.52 -->

RV1103B rkbin INI 例:RKBOOT/RV1103BMINIALL_AUTO_MERGE.ini.

usbplug/SPL/U ボットビルドオプション:

<!-- Chinese PDF p.52 -->

```text
CONFIG_SPI_FLASH_AUTO_MERGE=y
CONFIG_SPL_GPIO_SUPPORT=y
```

<!-- Chinese PDF p.52 -->

usbplug/SPL/U ボット DTS オプション:

<!-- Chinese PDF p.52 -->

```text
diff --git a/arch/arm/dts/rv1103b-u-boot.dtsi b/arch/arm/dts/rv1103b-u-boot.dtsi
index a31355a..88ceb85 100644
--- a/arch/arm/dts/rv1103b-u-boot.dtsi
+++ b/arch/arm/dts/rv1103b-u-boot.dtsi
@@ -67,12 +67,12 @@
 };

 &gpio1 {
-   u-boot,dm-pre-reloc;
+   u-boot,dm-spl;
    status = "okay";
 };

 &gpio2 {
-   u-boot,dm-pre-reloc;
+   u-boot,dm-spl;
    status = "okay";
 };

@@ -92,6 +92,7 @@
 };

 &sfc {
+   sfc-cs-gpios= <&gpio1 RK_PA5 GPIO_ACTIVE_LOW>, <&gpio2 RK_PA6 GPIO_ACTIVE_LOW>;
    u-boot,dm-spl;
    status = "okay";
    };
```

<!-- Chinese PDF p.52 -->

カーネルビルドオプション:

<!-- Chinese PDF p.53 -->

```text
CONFIG_MTD_SPI_NOR_AUTO_MERGE=y
```

<!-- Chinese PDF p.53 -->

カーネル DTS 参照:

<!-- Chinese PDF p.53 -->

```text
&fspi0 {
    sfc-cs-gpios = <&gpio1 RK_PA5 GPIO_ACTIVE_LOW>, <&gpio1 RK_PA6 GPIO_ACTIVE_LOW>;
    pinctrl-names = "default";
    pinctrl-0 = <&fspi_cs0n &fspi_cs1n>;
    status = "okay";

    flash@0 {
        compatible = "jedec,spi-nor";
        reg = <0>;
        spi-max-frequency = <75000000>;
        spi-rx-bus-width = <4>;
        spi-tx-bus-width = <1>;
    };
};

&pinctrl {
    fspi {
        fspi_cs0n: fspi-cs0n {
            rockchip,pins = <1 RK_PA5 RK_FUNC_GPIO &pcfg_pull_up>;
        };
        fspi_cs1n: fspi-cs1n {
            rockchip,pins = <1 RK_PA6 RK_FUNC_GPIO &pcfg_pull_up>;
        };
    };
};
```

<!-- Chinese PDF p.53 -->

#### 9.8.4 CSN1の設定 {#984-csn1-configuration}

<!-- Chinese PDF p.53 -->

RK が推奨する CSN1 GPIO ピンを使用してください。 責任あるハードウェアエンジニアからハードウェア図面を入手してください。 usbplug/SPL/U ボット DTS 例: RV1103B GPIO1A6 を GPIO1A7 に変更します。

<!-- Chinese PDF p.53 -->

```text
diff --git a/arch/arm/dts/rv1103b-u-boot.dtsi b/arch/arm/dts/rv1103b-u-boot.dtsi
index d346eae20bf..86265f76304 100644
--- a/arch/arm/dts/rv1103b-u-boot.dtsi
+++ b/arch/arm/dts/rv1103b-u-boot.dtsi
@@ -92,7 +92,7 @@
 };

 &sfc {
-       sfc-cs-gpios= <&gpio1 RK_PA5 GPIO_ACTIVE_LOW>, <&gpio1 RK_PA6 GPIO_ACTIVE_LOW>;
+       sfc-cs-gpios= <&gpio1 RK_PA5 GPIO_ACTIVE_LOW>, <&gpio1 RK_PA7 GPIO_ACTIVE_LOW>;
        u-boot,dm-spl;
        status = "okay";

diff --git a/arch/arm/mach-rockchip/rv1103b/rv1103b.c b/arch/arm/mach-rockchip/rv1103b/rv1103b.c
index 7353528afdd..8e30240076e 100644
--- a/arch/arm/mach-rockchip/rv1103b/rv1103b.c
+++ b/arch/arm/mach-rockchip/rv1103b/rv1103b.c
@@ -252,9 +252,9 @@ int arch_cpu_init(void)
        writel(0x00000000, USBPHY_APB_BASE + USBPHY_FSLS_DIFF_RECEIVER);

 #ifdef CONFIG_SPI_FLASH_AUTO_MERGE
-       /* gpio1a5/gpio1a6 cs-gpio */
+       /* gpio1a5/gpio1a7 cs-gpio */
        writel(0x00F00000, GPIO1_IOC_BASE + GPIO1A_IOMUX_SEL_1_0);
-       writel(0x0F000000, GPIO1_IOC_BASE + GPIO1A_IOMUX_SEL_1_1);
+       writel(0xF0000000, GPIO1_IOC_BASE + GPIO1A_IOMUX_SEL_1_1);
 #endif
 #endif
```

<!-- Chinese PDF p.54 -->

カーネル例: RV1103B GPIO1A6 を GPIO1A7 に変更:

<!-- Chinese PDF p.54 -->

```text
diff --git a/arch/arm/boot/dts/rv1103b-evb1-v10-spi-nor-auto-merge.dts b/arch/arm/boot/dts/rv1103b-evb1-v10-spi-nor-auto-merge.dts
index ae3fa579b05f..00bf8008e107 100644
--- a/arch/arm/boot/dts/rv1103b-evb1-v10-spi-nor-auto-merge.dts
+++ b/arch/arm/boot/dts/rv1103b-evb1-v10-spi-nor-auto-merge.dts
@@ -14,7 +14,7 @@ / {
 };

 &fspi0 {
-       sfc-cs-gpios = <&gpio1 RK_PA5 GPIO_ACTIVE_LOW>, <&gpio1 RK_PA6 GPIO_ACTIVE_LOW>;
+       sfc-cs-gpios = <&gpio1 RK_PA5 GPIO_ACTIVE_LOW>, <&gpio1 RK_PA7 GPIO_ACTIVE_LOW>;
        pinctrl-names = "default";
        pinctrl-0 = <&fspi_cs0n &fspi_cs1n>;
        status = "okay";
@@ -34,7 +34,7 @@ fspi_cs0n: fspi-cs0n {
                        rockchip,pins = <1 RK_PA5 RK_FUNC_GPIO &pcfg_pull_up>;
                };
                fspi_cs1n: fspi-cs1n {
-                       rockchip,pins = <1 RK_PA6 RK_FUNC_GPIO &pcfg_pull_up>;
+                       rockchip,pins = <1 RK_PA7 RK_FUNC_GPIO &pcfg_pull_up>;
                };
        };
 };
```

<!-- Chinese PDF p.54 -->

## 日 時 ツールの問題 {#10-tool-issues}

<!-- Chinese PDF p.54 -->

### 10.1 upgrade_toolでスタンドアローンGPTイメージを作成する {#101-creating-a-standalone-gpt-image-with-upgrade_tool}

<!-- Chinese PDF p.54 -->

Linux のアップグレードツール v1.67 以降を使用してください。

<!-- Chinese PDF p.54 -->

```text
./upgrade_tool gpt parameter.txt  gpt.img
```

<!-- Chinese PDF p.55 -->

### 10.2 boot_mergerで荷を下す荷役を解凍 {#102-unpacking-loader-with-boot_merger}

<!-- Chinese PDF p.55 -->

```text
./tools/boot_merger unpack -i rk356x_spl_loader_v1.01.102-528M-1115.bin -o .
```

<!-- Chinese PDF p.55 -->

### Androidのアップグレードツールで10.3 LoaderToDDR {#103-loadertoddr-in-the-android-upgrade-tool}

<!-- Chinese PDF p.55 -->

ツールローダーフィールドには2つの構成があります。

<!-- Chinese PDF p.55 -->

**1.** loader: アップグレードを開始し、プログラミング用のLoaderイメージからidb.imgを抽出します。

<!-- Chinese PDF p.55 -->

**2.** loaderToDDR:アップグレードのみを開始します。

<!-- Chinese PDF p.55 -->

### 10.4 idb_bootconfigの紹介 {#104-introduction-to-idb_bootconfig}

<!-- Chinese PDF p.55 -->

ROM コードは通常、SPI NORファームウェアを1つのデータラインで読み込みます。 詰め込まれた IDB ヘッダにbootconfigを追加すると、4行の転送を選択することで、読み込みを加速できます。 idb_bootconfigスクリプトは、このNORブートアクセラレーションをIDBに差し込みます。 パラメータはSPI NORデバイスによって異なります。 そのため、ソースは、固定されたデータでプレビルドされたイメージを埋めるのではなく、idb_bootconfigを追加することをお勧めします。 それ以外の場合は、各デバイスが独自のブート設定パラメータが必要です。

{% endraw %}
