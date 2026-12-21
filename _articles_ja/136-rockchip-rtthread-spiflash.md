---
title: Rockchip RTスレッド SPI フラッシュ 開発者ガイド
description: Rockchip RTスレッド SPI フラッシュ 開発者ガイド — V1.4.0
excerpt: Rockchip RTスレッド SPI フラッシュ 開発者ガイド — V1.4.0
translation_key: 136-rockchip-rtthread-spiflash
slug: 136-rockchip-rtthread-spiflash
lang: ja
date: '2026-10-23'
author: ArmSoM 編集部 · Rockchip 資料に基づく
category: storage
products: []
tags:
- ArmSoM
- Rockchip
- SPI
- RTスレッド
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

RK RT-Thread SDK のRockchipプラットフォームリファレンスでは、RK2108/RK2118 を含むソースにリストされているチップをカバーしています。ArmSoM ボードのサポートと一致することは、未確認です。ハードウェア検証は行いません。SoC、SDK/BSP、RT-Thread バージョン、コントローラタイプ、IOMUX、配線、電圧ドメインのアダプターは適応前に行われます。コマンドとテスト結果は、ソース例ではなく、ArmSoM 測定ではなく、ハードウェアやフラッシュは実行されません。中国語の元の作業は、4つの言語のみが実行されます。

RK-KF-YF-080 · V1.4.0

[ArmSoM Docs](https://docs.armsom.org/)・[RT-Thread](https://github.com/RT-Thread/rt-thread)

<!-- cn PDF p.5 -->

## 1. . 導入事例 {#1-introduction}

<!-- cn PDF p.5 -->

### 1.1 対応機器 {#11-supported-devices}

<!-- cn PDF p.5 -->

SPI NORは、他の小さな不揮発性記憶、いくつかのピンと単純なプロトコルよりも高速な読み取り値が小さいパッケージを提供しています。一般的なデバイスは、1/2 / 4ラインの転送をサポートし、ビットフリップを抵抗し、コマンド/アドレスの後待ちなしでバイトのアドレスを割り当て、読み出し、XIPを有効にします(ソース:「Excute In Place」)。 RK RTOS SPIフラッシュは、一般的なNORインタフェースと自動XIPを提供します。
SPI NANDは、同じコントローラをNORとして使用し、RT-Thread SDKによってサポートされています。ただし、NANDはFTLまたはFTL-awareファイルシステムを必要とし、実質的なRAM /コードを消費し、一般的な安定性のみを提供します。 電力損失時の供給安定性が重要であり、異常な電力損失に脆弱なMCU製品を作る。 したがって、ソースは、限られた読み取り専用のファームウェア拡張シナリオを除き、NANDストレージを捨てます。

<!-- cn PDF p.5 -->

### 1.2 ホストのコントローラー {#12-host-controllers}

<!-- cn PDF p.5 -->

RK SPI フラッシュは、FSPI、SFC、SPI を使用できます。
- FSPI(フレキシブルなシリアル周辺インターフェース):SPI NOR/NANDとSPI PSRAM / SRAM;標準SPI(単一行)、デュアル、クワッド、およびオクタリング、バージョンによってはSDRおよびDTR、XIP、組み込みDMA。
- SFC(シリアルフラッシュコントローラー):SPI NOR/NANDおよびSPI PSRAM/SRAM;標準/デュアル/クォード;SDR;内蔵DMA。
- 一般SPI(シリアル周辺インターフェース):SPI NOR/NANDおよびSPI PSRAM;標準単線SPI;SDR;外部DMA。

<!-- cn PDF p.6 -->

### 1.3 NORフラッシュXIP {#13-nor-flash-xip}

<!-- cn PDF p.6 -->

XIP(eXecute In Place)は、コードをRAMにコピーする代わりに、CPUフェッチの指示を直接取得することができます。 実行アドレスはマップされたアドレスです。 NOR XIPは読み取り専用なので、コードと読み取り専用の情報のみがそこにあります。 FSPIはまた、読み取り専用SRAMのようにフラッシュにアクセスするためのDSPや他のマスターを可能にします。 TRM FSPIを参照してください。
NOR読み取りAPIは、XIP読み取り(マッピングされたアクセス、冗長登録設定、プレフェッチ、高効率)、CPU読み取り(構成コントローラとCPUでFIFOデータを移動する)を使用できます。 XIP読み取りはデフォルトです。 RT_SNOR_XIP_DATA_BEGINは、開始範囲を設定します。 327680の場合、 [0:327680]はCPU読み取りと[327680,end]はXIP読み取りを使用します。

<!-- cn PDF p.6 -->

### 1.4 SPI フラッシュ ドライバーのフレームワーク {#14-spi-flash-driver-framework}

<!-- cn PDF p.6 -->

FSPI/SFC/SPI を適応させるために、フレームワークはコントローラーレイヤーを抽象化します。NOR には 4 つのレイヤーがあります。MTD と RTOS ドライバー (デバイス登録、HAL_SNOR でコントローラー/操作を登録し、読み書き/消去をラップします)。 HAL_SNOR プロトコル; コントローラ。このソースは、3 つリストしているにもかかわらず、これらの 2 つのコントローラータイプを呼び出します。

<!-- cn PDF p.6 -->

![中国のソース図(p.6)](/assets/localized/figures/en/a38f485f1af22e0febf2.webp)

*中国語のソース図(p.6)*

<!-- cn PDF p.7 -->

FSPI 実装: drv_snor.c は、FSPI HAL の読み込み/書き込みを SPI_Xfer としてラップし、FSPI ホストと SPI_Xfer を HAL_SNOR で登録し、読み書き/消去機能をラップし、MTD で OS デバイスを登録します。 hal_snor.c は、NOR プロトコルを実装します。 hal_fspi.c は、コントローラーを実装します。
SPI の実装: drv_snor.c は、SPI OS ドライバーの読み取り/書き込みを SPI_Xfer にラップし、ホストと SPI_Xfer を HAL_SNOR で登録し、プロトコルの読み込み/書き込み/消去をラップし、MTD デバイスを登録します。 hal_snor.c はプロトコルを実行します。 hal_spi.c は、低レベルのコントローラーを提供し、SpiDevice.c が RTOS SPI ドライバーを登録してラップします。 注意:

<!-- cn PDF p.7 -->

1. 実装は、図に直接対応します。

<!-- cn PDF p.7 -->

2. RK SPI DMAは、OSドライバに存在する。SPIは他のデバイスにも機能し、ハードウェアのリソース境界保護も必要です。そのため、フラッシュフレームワークはOS SPIインターフェイスを使用し、HAL hal_spi.cに直接取り付ける必要はありません。

<!-- cn PDF p.7 -->

### 1.5 FSPI チップ機能 {#15-fspi-chip-features}

<!-- cn PDF p.7 -->

オープンソースストレージを使用した SoCs のみがリストされています。

<!-- cn PDF p.7 -->

| SOC | FSPI/SFC IO 最高レート | FSPI/SFC データ io ライン | XIP のサポート |
| --- | --- | --- | --- |
| RK2108/Piscesの特長 | 150MHz | x1\x2\x4 SDR の | Y |
| RK2206 | 150MHz | x1\x2\x4 SDR の | Y |
| RK2118 | SDR:133MHz DTR:80MHz | x1\x2\x4 SDR x4 DDR と DQS なしの x8 DDR と DQS なし | Y |

<!-- cn PDF p.7 -->

APサポート:Rockchip_Developer_Guide_Linux_Flash_Open_Source_Solution_CN.md。x1は、一般的に標準SPI、x2デュアル、x4クワッド、x8オクタルです。 SDRへのクワッドデフォルト; DQSでDDRへのオクタルデフォルト。

<!-- cn PDF p.8 -->

## 2. . SPI NOR(スピ ノース) {#2-spi-nor}

<!-- cn PDF p.8 -->

### 2.1 構成 {#21-configuration}

<!-- cn PDF p.8 -->

#### 2.1.1 フレームワーク {#211-framework}

<!-- cn PDF p.8 -->

| タイプ | メモリ | コントローラーのドライバー | Flashフレームワーク |
| --- | --- | --- | --- |
| SPI NOR | SPI NOR | 半径: lib/hal/src/hal_fspi.c RTスレッド: bsp/rockchip/commob/drv_snor.c | 半径: lib/hal/src/hal_snor.c |

<!-- cn PDF p.8 -->

RT-Thread HAL root: bsp/rockchip/common/hal です。サポートされているNORデバイスは lib/hal/src/hal_snor.c にあります。他のサポートファイルは同じディレクトリにあります。フラッシュ ID またはパッケージのマークをソースにマッチします。ソフトウェアは、ID とデフォルトでデバイスを識別し、最も広いサポート転送にします。ドライバーマクロを使用して幅を削減します。

<!-- cn PDF p.8 -->

#### 2.1.2 ドライバー構成 {#212-driver-configuration}

<!-- cn PDF p.8 -->

物理的なSPIフラッシュコントローラーを最初に識別し、一致の解決を選んで下さい。 基本メニュー設定エントリ:

<!-- cn PDF p.8 -->

```text
RT-Thread rockchip common drivers  --->
    [*] Enable ROCKCHIP SPI NOR Flash
    (80000000) Reset the speed of SPI Nor flash in Hz
    [ ]   Set SPI Host DUAL IO Lines /* 如果 FSPI 主控仅预留 IO0~1,应使用 Dual mode */
            Choose SPI Nor Flash Adapter (Attach FSPI controller to SNOR) --->
```

<!-- cn PDF p.8 -->

構成の定義:

<!-- cn PDF p.9 -->

```text
RT_USING_MTD_NOR=y
RT_USING_SNOR=y
RT_SNOR_SPEED=80000000 /* IO 接口速率 */
# RT_SNOR_DUAL_IO=n /* 默认不配置，Quad SPI 限制为 Duad SPI 使用 */
# RT_SNOR_XIP_DATA_BEGIN=0 /* 默认不配置，XIP 读接口实现起始地址，详细参考 “Nor Flash XIP 技术”说明 */
RT_USING_SNOR_FSPI_HOST=y /* FSPI 控制器方案 */
# RT_USING_SNOR_SFC_HOST=y /* SFC 控制器方案 */
# RT_USING_SNOR_SPI_HOST=y /* SPI 控制器方案 */
# RT_SNOR_SPI_DEVICE_NAME="spi2_0" /* SPI 控制器方案，指定目标控制器 */
RT_USING_DFS_MNTTABLE=y                # 启动 DFS mnt table 自动挂载支持
RT_USING_DFS_ELMFAT=y                  # 启用 elm FatFs
RT_DFS_ELM_MAX_SECTOR_SIZE=4096        # 设置 elm FatFs sector size，设定固定为 4KB
```

<!-- cn PDF p.9 -->

#### 2.1.3 仕切りテーブル {#213-partition-table}

<!-- cn PDF p.9 -->

NORは、ロックチップ/Rockchip_Developer_Guide_RT-Thread_CN.md の「Partition table Configuration」を参照してください。FLAG [8,9] プロパティが 1、2または 3 で RT-Thread デバイスとして登録されます。例えば、root は通常 Flag=0x305 があり、root ブロックデバイスとして登録されています。

<!-- cn PDF p.9 -->

#### 2.1.4 パーティションの生成、解析、登録 {#214-generate-parse-and-register-partitions}

<!-- cn PDF p.9 -->

RK RT-Thread ファームウェアは、RK_PARTITION をフラッシュの 2KB に搭載しています。 setting.iniのパーティション情報を調節します。 NOR初期化後、ダウンロードしたテーブルはdrv_snor.cのsnor_partition_initで解析・登録されています。 デバイス登録を以下でチェック:

<!-- cn PDF p.9 -->

```text
msh />list_device
device          type         ref count
------- -------------------- ----------
root     Block Device         1            /* 分区名 root，分区类型 block 设备，Nor flash 支持 setting.ini 修改设定为 MTD 设备 */
snor     MTD Device           0            /* SPI Nor 根存储设备，分区读写最终接入到该 节点完成读写擦除 */
```

<!-- cn PDF p.9 -->

#### 2.1.5 エルム ・ ファットとマウント {#215-elm-fat-and-mounting}

<!-- cn PDF p.9 -->

RT-Thread elm-fat サポート:

<!-- cn PDF p.10 -->

```text
RT-Thread Components --->
    Device virtual file system  --->
    [*] Using device virtual file system
    [*]   Using mount table for file system /* 实现相应注册分区表，可实现分区上电自动挂 载 */
    [*]   Enable elm-chan fatfs /* fat 文件系统 */
        elm-chan's FatFs, Generic FAT Filesystem Module  --->
        (4096) Maximum sector size to be handled. /*对于 SPI Nor 产品必须修改为 4096 */
```

<!-- cn PDF p.10 -->

CONFIG_RT_USING_DFS_MNTTABLE が有効になっていると、mnt.c のパーティション登録を追加し、例えば root で /:

<!-- cn PDF p.10 -->

```text
const struct dfs_mount_tbl mount_table[] =
{
    {"root", "/", "elm", 0, 0},
    {0}
};
```

<!-- cn PDF p.10 -->

カスタムマウントシーケンスの使用:

<!-- cn PDF p.10 -->

```text
dfs_mount("root", "/", "elm", 0, 0)
```

<!-- cn PDF p.10 -->

コマンド:

<!-- cn PDF p.10 -->

```text
mount root / elm
```

<!-- cn PDF p.10 -->

elm-fat イメージのフォローは ./bsp/rockchip/tools/mkroot.sh; キーコマンド: mkfs.fat.

<!-- cn PDF p.10 -->

### 2.2 XIP 実装ノート {#22-xip-implementation-notes}

<!-- cn PDF p.10 -->

NORは、FSPI ベースの NOR ソリューションで、自動的に XIP をサポートしています。以下のノートは製品の使用に関心を寄せています。

<!-- cn PDF p.10 -->

#### 2.2.1 XIP を有効にする {#221-enable-xip}

<!-- cn PDF p.10 -->

FSPI フラッシュは、ドライバーの設定で設定されているため、デフォルトでは XIP が有効になります。無効にするには、「FSPI XIP を有効にする」をオフにします。

<!-- cn PDF p.10 -->

#### 2.2.2 ランタイムXIPスイッチ {#222-runtime-xip-switching}

<!-- cn PDF p.10 -->

フレームワークは、必要に応じてXIPを自動的に切り替えます。ユーザーはスイッチを呼び出す必要はありません。XIPオフ:

<!-- cn PDF p.11 -->

NOR消去/書き込みは長時間かかり、XIP中にサポートされていない。 削除/書き込みリクエストには、ファイルシステム書き込みを含むソフトウェアはXIPを中断し、FSPIを通常のモードに切り替えます。 間隔でXIPは利用できません。 順序を中断して下さい:

<!-- cn PDF p.11 -->

1. 影響を受けたマスターがXIPアクセスを中断するのを通知します。

<!-- cn PDF p.11 -->

2. グローバルな割込みを無効化するため、NORに格納されているCPU XIPコードを割込みできません。

<!-- cn PDF p.11 -->

3. 無効なXIP。

XIP 上: 消去/書き込みが完了した後、FSPI はアイドル状態です。ドライバーは XIP を復元します。そのため、消去/書き込みが実行されていないときはいつでも有効にされます。順序を再開します。

<!-- cn PDF p.11 -->

1. XIP を有効にします。

<!-- cn PDF p.11 -->

2. グローバル割込みを有効にします(文字通り「グローバルターミナル」と言います)、編集ノートのソースtypoとして保持されます。

<!-- cn PDF p.11 -->

3. 中断されたすべてのデバイスをXIPを再開するように通知します。 エントリーポイント:

<!-- cn PDF p.11 -->

```text
static rt_base_t snor_xip_suspend(void)
static void snor_xip_resume(rt_base_t level)
```

<!-- cn PDF p.11 -->

概要:FSPI ドライブ NOR はデフォルトで XIP を有効にします。FSPI はアイドルですが、対応するデバイスはマッピングされた XIP メモリを介してNOR を読むことができます。消去/書き込みは XIP を無効にします。スイッチングは、デバイスを通知して、上記のようにアクセスを停止/再開する必要があります。XIP を無効にすると、グローバル割込みも無効になります。

<!-- cn PDF p.11 -->

### 2.3 API の例 {#23-api-examples}

<!-- cn PDF p.11 -->

#### 2.3.1 SNOR MTDバイトデバイス {#231-snor-mtd-byte-device}

<!-- cn PDF p.11 -->

snor_test.c で _at_snor_test を参照してください。

<!-- cn PDF p.11 -->

```text
snor_device = (struct rt_mtd_nor_device *)rt_device_find("snor");
rt_mtd_nor_erase_block(snor_device, test_lba * block_size, block_size);
rt_mtd_nor_write(snor_device, test_lba * block_size, (const rt_uint8_t
*)pwrite32, block_size);
rt_mtd_nor_read(snor_device, test_lba * block_size, (rt_uint8_t *)pread32,
block_size);
```

<!-- cn PDF p.11 -->

snorはバイトデバイスです。 rt_mtd_nor_erase_blockはバイト、最小アライメント4096バイト(フラッシュセクタサイズ)を使用します。 rt_mtd_nor_write /リーダーはバイト、最低1バイトを使用します。 RKパーティションテーブルユニットはセクター(512B)です。 単位を変換して情報にアクセスします。

<!-- cn PDF p.12 -->

#### 2.3.2 パーティションMTDバイトデバイス {#232-partition-mtd-byte-device}

<!-- cn PDF p.12 -->

NORドライバはテーブルを解析し、選択したパーティションを登録します。 setting.ini MTDパーティションは、SNOR MTDと同じAPIを持つバイトデバイスとして登録されます。

<!-- cn PDF p.12 -->

```text
snor_device = (struct rt_mtd_nor_device *)rt_device_find("xxxx");
rt_mtd_nor_erase_block(snor_device, test_lba * block_size, block_size);
rt_mtd_nor_write(snor_device, test_lba * block_size, (const rt_uint8_t
*)pwrite32, block_size);
rt_mtd_nor_read(snor_device, test_lba * block_size, (rt_uint8_t *)pread32,
block_size);
```

<!-- cn PDF p.12 -->

#### 2.3.3 仕切りブロック装置 {#233-partition-block-device}

<!-- cn PDF p.12 -->

setting.iniブロックパーティションは、ブロックデバイスとして登録されます。標準RTスレッド読み取り/書き込みを使用してください。セクターユニットは4KBです。

<!-- cn PDF p.12 -->

### 2.4 試験ドライバー {#24-test-driver}

<!-- cn PDF p.12 -->

SPIフラッシュ開発中に以下の簡単な読み取り/書き込みテストを含める。

<!-- cn PDF p.12 -->

#### 2.4.1 ドライバー構成 {#241-driver-configuration}

<!-- cn PDF p.12 -->

```text
RT-Thread bsp test case  --->
    RT-Thread Common Test case  --->
        [*] Enable BSP Common TEST
        [*]   Enable BSP Common SNOR TEST (NEW)
```

<!-- cn PDF p.12 -->

成功した構成は、mshでsnor_testを公開します。

<!-- cn PDF p.12 -->

#### 2.4.2 コマンドをテストする {#242-test-commands}

<!-- cn PDF p.12 -->

助けを借りてsnor_testを入力します。以下のすべてのコマンド単位はバイトです。

<!-- cn PDF p.13 -->

```text
1. snor_test write offset size
2. snor_test read offset size loop
3. snor_test erase offset
4. snor_test stress offset size loop
5. snor_test io_stress offset size loop width rw
6. snor_test pm_test
like:
        snor_test write 2097152 4096
        snor_test read 2097152 4096 2000
        snor_test erase 2097152
        snor_test stress 2097152 2097152 5000
        snor_test io_stress 2097152 2097152 5000 4
        snor_test pm_test
```

<!-- cn PDF p.13 -->

offset: バイトのオフセットは、XIPアドレスではなく、小数だけ、六角形の非相続的です。 ストレス: 増分パターンデータ。 io_stressの幅: 順序はIO状態を悪化させます。 幅4はクワッド固有の、幅8 Octal特異的です。 rw:1 書き込みのみ(消去を含む)、2 読み取り専用、3 読み込み/書き込み。

<!-- cn PDF p.13 -->

#### 2.4.3 コマンド例 {#243-command-examples}

<!-- cn PDF p.13 -->

##### 2.4.3.1 読み取り速度 {#2431-read-rate}

<!-- cn PDF p.13 -->

```text
msh >snor_test read 2097152 4096 2000
[SNOR TEST] read:  30219d00 + 0x0:0x00000200,0x0000000f,0x000000ff,0x00000000,
[SNOR TEST] read:  30219d00 + 0x10:0x000000ff,0x000000cc,0x000000c3,0x000000cc,
[SNOR TEST] read:  30219d00 + 0x20:0x000000c3,0x0000003c,0x000000cc,0x000000ff,
[SNOR TEST] read:  30219d00 + 0x30:0x000000fe,0x000000ff,0x000000fe,0x000000ef,
snor read speed: 143719 KB/s
```

<!-- cn PDF p.13 -->

##### 2.4.3.2 クォードのフラッシュ信号テスト {#2432-quad-flash-signal-test}

<!-- cn PDF p.13 -->

筆記試験:

<!-- cn PDF p.13 -->

```text
snor_test io_stress 2097152 2097152 5000 4 1
```

<!-- cn PDF p.13 -->

読書信号のテスト:

<!-- cn PDF p.13 -->

```text
snor_test io_stress 2097152 2097152 5000 4 2
```

<!-- cn PDF p.14 -->

##### 2.4.3.3 八角フラッシュ信号テスト {#2433-octal-flash-signal-test}

<!-- cn PDF p.14 -->

筆記試験:

<!-- cn PDF p.14 -->

```text
snor_test io_stress 2097152 2097152 5000 8 1
```

<!-- cn PDF p.14 -->

読書信号のテスト:

<!-- cn PDF p.14 -->

```text
snor_test io_stress 2097152 2097152 5000 8 2
```

<!-- cn PDF p.14 -->

### 2.5 トラブルシューティング {#25-troubleshooting}

<!-- cn PDF p.14 -->

フラッシュ登録の確認方法は? list_device を使って、いびきを探します。

「Init はエラー ret= -19」 が snor_adapt の初期化ステータスを報告します。-1 は、NOR ID が 0xff であることを意味します。 回路/シグナルを検査します。 -19 はデバイスがサポートされていないことを意味します。 RK エンジニアリングにそれを追加するよう依頼してください。 -22 は SPI コントローラーが見つかりませんでした。

常にXIP廃棄物の電力を埋め込んだか? FSPIは、アイドルがCSを解放した後にタイムアウトし、NORの低電力アイドルを可能にし、差は大きくない。

複数のXIPマスター?バスは、リクエストを仲裁し、シリアライズします。 リクエストを終わらせると、バスの待ち時間があります。

頻繁なファイルシステムが書きますか? SRAM/PSRAM にコードを置き、FSPI XIP を無効にします。それ以外の場合は RTOS のリアルタイム動作が苦しむ。XIP でコードが実行されると、NOR 消去/書き込みを最小限に抑えます。

読み出しはXIPを無効にしますか? いいえ。ドライバーはXIPを介して直接読みます。

フラッシュパーティションテーブルなしでパーティションを取り付けることができますか? いいえ。テーブルはフラッシュの先頭に格納する必要があります。 現在のRK NORドライバは、テーブルを格納したパーサー/マウントのみです。

<!-- cn PDF p.14 -->

## 3. . SPI の否定的 {#3-spi-nand}

<!-- cn PDF p.15 -->

### 3.1 ノート {#31-notes}

<!-- cn PDF p.15 -->

#### 3.1.1 RK SPI 否定的な貯蔵 {#311-rk-spi-nand-storage}

<!-- cn PDF p.15 -->

| ファイルシステム | 更新情報 |
| --- | --- |
| FATFS | USB/プログラマー/OTA |

<!-- cn PDF p.15 -->

### 3.2 設定 {#32-configuration}

<!-- cn PDF p.15 -->

#### 3.2.1 フレームワーク {#321-framework}

<!-- cn PDF p.15 -->

![中国のソース図(p.15)](/docs/rockchip-rtthread-spiflash/assets/cn-p015-figure-01.webp)

*中国語のソース図(p.15)*

<!-- cn PDF p.16 -->

| タイプ | メモリ | ドライバー |
| --- | --- | --- |
| SPI ナンド | SPI ナンド | DHARA FTL: bsp/rockchip/common/dhara/ RTT Mini FTL: bsp/rockchip/common/mini_ftl.c RTT SPI ナンド: bsp/rockchip/common/drv_spinand.c HAL SPI ナンド: lib/hal/src/hal_spinand.c HAL コントローラー: lib/hal/src/hal_fspi.c |

<!-- cn PDF p.16 -->

HAL root: bsp/rockchip/common/hal に対応しました。NAND デバイスは lib/hal/src/hal_spinand.c です。他のデバイスサポートは、そのディレクトリにあります。フラッシュ ID またはパッケージマークをマッチします。ドライバーは、サポートされている IO の ID とデフォルトを検出し、マクロを使用して幅を削減します。

<!-- cn PDF p.16 -->

#### 3.2.2 ドライバー構成 {#322-driver-configuration}

<!-- cn PDF p.16 -->

ソリューションを選択する前に、実際のSPIフラッシュコントローラーを特定します。 基本メニュー設定エントリ:

<!-- cn PDF p.16 -->

```text
RT-Thread rockchip common drivers  --->
    [*] Enable ROCKCHIP SPI Nand Flash
    (80000000) Reset the speed of SPI Nand flash in Hz
    (y)   Support mini ftl
          Choose SPI Nor Flash Adapter (Attach FSPI controller to SNOR) --->
            Attach FSPI controller to SPINAND
    [ ]     extend fspi cs1 as SPINAND device (NEW)
```

<!-- cn PDF p.16 -->

構成の定義:

<!-- cn PDF p.16 -->

```text
RT_USING_SNOR=n                        # 关闭 SPI Nor 驱动，通常外设仅有一种 SPI Flash
RT_USING_MTD_NAND=y
RT_USING_SPINAND=y
RT_SPINAND_SPEED=80000000              # IO 接口速率
RT_USING_SPINAND_FSPI_HOST=y           # FSPI 控制器方案
RT_USING_FTL=y                         # 启用 SPI Nand FTL 存储管理算法
RT_USING_DHARA=y                       # 启用 SPI Nand DHARA FTL 存储管理算法（与 Mini FTL 兼容）
RT_USING_DFS_MNTTABLE=y                # 启动 DFS mnt table 自动挂载支持
RT_USING_DFS_ELMFAT=y                  # 启用 elm FatFs
RT_DFS_ELM_MAX_SECTOR_SIZE=2048        # 设置 elm FatFs sector size，设定为 flash pagesize，通常为 2KB/4KB，参考颗粒手册
```

<!-- cn PDF p.16 -->

また、XIPが無効になっていることを確認します。XIP = rtconfig.pyのN'。

<!-- cn PDF p.17 -->

#### 3.2.3 FTLアルゴリズム {#323-ftl-algorithms}

<!-- cn PDF p.17 -->

##### 3.2.3.1 DHARA FTL(ダラ・フタ) {#3231-dhara-ftl}

<!-- cn PDF p.17 -->

Dhara(pronounced Dæ:ra)は、リソース・制約のNANDシステム用のオープンソースのFTLで、標準の読み取り/書き込みでミュータブルなブロックインターフェイスを提供します。
- 摩耗のレベリング: ほとんどの1で2つのブロックの消去数が異なります。
- GCの速度は、スペアスペースの費用でGC比を通すことができます。
- 論理学セクターの書き込み/トリムは原子です。 電力損失は、最後の同期点に戻ります。 同期は、固定間隔で発生したり、要求に応じて明示的に発生します。
- 均一に分散した悪いブロックで、スタートアップを含むすべての操作は、チップサイズnの最悪のO(ログn)時間を持っています。
DHARA は、パーティションブロックデバイス API が DHARA とセクター サイズ等しいページサイズを有効化し、通常 2KB/4KB を使用します。 制限: NAND 空間全体が FTL 管理スペースとしてサポートされるだけにデフォルトで制限されます。
アプリケーション: NAND と 1 つの FSPI ファームウェア/ユーザーデータを格納します。 CS0 NOR ファームウェア (XIP 無効) と CSN1 NAND の一括ユーザーデータ。 FSPI0 NOR ファームウェアと FSPI1 NAND の複数の FSPI バルク データ。

<!-- cn PDF p.17 -->

##### 3.2.3.2ミニFTLドライバ {#3232-mini-ftl-driver}

<!-- cn PDF p.17 -->

ミニFTLは標準のFTLレイヤーではありません。これは、主にパーティションファームウェアアップデートのために、基本的な悪いブロック管理のみを提供します。 これは、読み取り専用のファイルシステム用の同じ名前のブロックデバイスとして、rootという名前のパーティションを登録します。

<!-- cn PDF p.17 -->

#### 3.2.4 仕切りテーブル構成 {#324-partition-table-configuration}

<!-- cn PDF p.17 -->

##### 3.2.4.1 パーティション計画 {#3241-partition-planning}

<!-- cn PDF p.17 -->

128KB/256KB ブロック用の 256KB へのパーティションの開始とサイズを合わせます。悪いブロックの置換スペースを予約します。テーブルのパーティションを除き、小さなパーティションは 1〜2 フラッシュブロックを必要とします。 8MB の上のパーティションは1%スペアが必要です。 2MBを最後に4つの悪いブロックテーブルブロックと1つの優れたバックアップテーブルブロックのために準備します。 128KB / 256KBブロックと互換性があります。 A / Bの分割はOTAに推奨されます。

<!-- cn PDF p.18 -->

##### 3.2.4.2 RK パーティション拡張 {#3242-rk-partition-extension}

<!-- cn PDF p.18 -->

RK のカスタムテーブルは GPT に似ていますが、RV1107/8 や MCU を中心に、リソースが少ないので、より速く初期化します。NAND は、DHARA FTL 管理として最後のパーティションを登録するデフォルトで、通常はファイルシステム用の root ユーザーパーティションです。

<!-- cn PDF p.18 -->

##### 3.2.4.3 GPT拡張子 {#3243-gpt-extension}

<!-- cn PDF p.18 -->

RK SDKはGPTパーティションの拡張機能もサポートしています。最後のパーティションのデフォルトはDHARA FTL管理で、通常はファイルシステムをマウントするためのルートです。

<!-- cn PDF p.18 -->

##### 3.2.4.4 カスタムROOTパーティション {#3244-custom-root-partition}

<!-- cn PDF p.18 -->

パーティションテーブルの拡張子がなければ、drv_spinand.cでこの単一のROOT定義を考慮する:

<!-- cn PDF p.18 -->

```text
RT_ROOT_PART_OFFSET
RT_ROOT_PART_SIZE
```

<!-- cn PDF p.18 -->

単位は、セクター、512B/セクタです。 RK3308 RTスレッドbuild.shは、ビルドスクリプトにこれらの定義を結合する例を提供します。

<!-- cn PDF p.18 -->

#### 3.2.5 パーズし、パーティションを登録する {#325-parse-and-register-partitions}

<!-- cn PDF p.18 -->

NANDの初期化後、パーティションテーブル構造を解析し、最後のパーティションを登録します。 以下のように登録を確認します。

<!-- cn PDF p.18 -->

```text
msh />list_device
device          type         ref count
------- -------------------- ----------
userdata Block Device         0            /* DHARA FTL 实现，分区类型 block 设备， 通常为可读写 FAT 文件系统 */
root     Block Device         1            /* Mini FTL 实现，分区类型 block 设备，通 常为只读 FAT 文件系统 */
spinand  MTD Device           0            /* SPI Nand MTD 设备，分区读写最终接入到该 节点完成读写擦除 */
```

<!-- cn PDF p.18 -->

### 3.3 PC 書き込みツール {#33-pc-flashing-tools}

<!-- cn PDF p.18 -->

Windows/Linux 用の SocToolKit を使う。量産ツールのマッチングが実現します。OTA では、A/B パーティションが推奨されます。

<!-- cn PDF p.19 -->

分離した画像や詰め込まれた画像でも、NANDは最終的にパーティションごとに更新されます。RK Partitionは別々のイメージをサポートしていますが、Firmware.imgではありません。GPTは別々の画像とupdate.imgをサポートしています。その他の拡張子は別々の画像のみをサポートしています。

<!-- cn PDF p.19 -->

### 3.4 API の例 {#34-api-examples}

<!-- cn PDF p.19 -->

![中国のソース図(p.19)](/assets/localized/figures/en/a3ebe823eb205928fb1e.webp)

*中国語のソース図(p.19)*

<!-- cn PDF p.19 -->

#### 3.4.1 MTDバイトデバイス基本API {#341-mtd-byte-device-basic-api}

<!-- cn PDF p.19 -->

spinand_test.c の spinand_test を参照してください。

<!-- cn PDF p.19 -->

```text
mtd_dev = (struct rt_mtd_nor_device *)rt_device_find("spinand0");
rt_mtd_nand_check_block(mtd_dev, block);
rt_mtd_nand_erase_block(mtd_dev, block);
rt_mtd_nand_write(mtd_dev, page_addr + i, (const rt_uint8_t *)buffer, mtd_dev->page_size, RT_NULL, 0);
rt_mtd_nand_read(mtd_dev, page_addr + i, (rt_uint8_t *)buffer, mtd_dev->page_size, RT_NULL, 0);
```

<!-- cn PDF p.19 -->

Spinand0はバイトデバイスです。 rt_mtd_nand_check_blockは、悪い、良いブロックのために偽りなくtrueを返します。 ソース名 rt_mtd_nor_erase_block(ユニット:ブロック)とrt_mtd_nor_write /リーダー(バイト、ページサイズアライメント、通常2KB / 4KB;フラッシュマニュアルを参照してください)ここで; これらのNOR名は保持され、サイレントに修正されていません。 RKパーティションテーブルユニットは、適切に変換されます。

<!-- cn PDF p.20 -->

#### 3.4.2 小型 FTL: OTA/filesystem API {#342-mini-ftl-otafilesystem-api}

<!-- cn PDF p.20 -->

OTA は mini_ftl_test_one_flash_block を spinand_test.c で見ます:

<!-- cn PDF p.20 -->

```text
rt_uint32_t block_size = mtd_dev->pages_per_block * mtd_dev->page_size;
mtd_dev = (struct rt_mtd_nor_device *)rt_device_find("spinand0");
mini_ftl_erase(mtd_dev, addr, block_size);
mini_ftl_write(mtd_dev, buffer, addr, block_size);
mini_ftl_read(mtd_dev, buffer, addr, block_size);
```

<!-- cn PDF p.20 -->

mini_ftl_erase:バイト、ブロックサイズアライメント。 mini_ftl_write:バイト、ページサイズアライメント; 書き込み前の消去。 mini_ftl_read:バイト、ページサイズアライメント。 OTAはバッファをblock_sizeに揃え、一回の呼び出しで消去/書き込み/読み取り検証を完了します。 エルムFを更新する前にパーティション全体を削除します。 RK Partition information: rk_partition_list; GPT: dfs_part_list、現在名前情報なしで。
パーティション構成では、名前付きルートパーティションは、読み取り専用のファイルシステム用のMini FTLを使用してルートブロックデバイスとして登録されます。 画像のみをフラッシュします。 オンラインのフォーマットはありません。

<!-- cn PDF p.20 -->

#### 3.4.3 DHARA FTLファイルシステムAPI {#343-dhara-ftl-filesystem-api}

<!-- cn PDF p.20 -->

パーティションの設定後、最後のパーティションは、読み書きファイルシステム用のDHARA FTLを使用して同じ名前のブロックデバイスになります。 画像の書き込みとオンラインフォーマットがサポートされています。

<!-- cn PDF p.20 -->

### 3.5 ファイルシステム {#35-filesystems}

<!-- cn PDF p.20 -->

#### 3.5.1 エルムFatFsサポート {#351-elm-fatfs-support}

<!-- cn PDF p.20 -->

小型 FTL ブロック デバイスは読み取り専用で、FAT をマウントし、FAT ファームウェアのイメージをそのまま取り、オンラインでフォーマットすることはできません。 DHARA FTL ブロック デバイスは読み書き、FAT をマウントし、DHARA ファームウェアイメージとしてラップされた FAT イメージを必要とし、オンライン フォーマットをサポートします。

<!-- cn PDF p.21 -->

##### 3.5.1.1 マウントパーティション {#3511-mount-partitions}

<!-- cn PDF p.21 -->

CONFIG_RT_USING_DFS_MNTTABLE では、mnt.c に root が / にマウントされているように登録を追加します。

<!-- cn PDF p.21 -->

```text
const struct dfs_mount_tbl mount_table[] =
{
    {"root", "/", "elm", 0, 0},
    {0}
};
```

<!-- cn PDF p.21 -->

カスタムマウントシーケンスの場合:

<!-- cn PDF p.21 -->

```text
dfs_mount("root", "/", "elm", 0, 0)
```

<!-- cn PDF p.21 -->

コマンド:

<!-- cn PDF p.21 -->

```text
mount root / elm
```

<!-- cn PDF p.21 -->

##### 3.5.1.2 オンラインパーティションのフォーマット {#3512-online-partition-formatting}

<!-- cn PDF p.21 -->

```text
mkfs -t elm userdata
```

<!-- cn PDF p.21 -->

root は読み取り専用です: マウントのみ、オンラインのフォーマットはありません。

<!-- cn PDF p.21 -->

##### 3.5.1.3 エルムファット画像をオフラインで準備する {#3513-prepare-elm-fat-images-offline}

<!-- cn PDF p.21 -->

./bsp/rockchip/tools/mkroot.sh を mkfs.fat を使ってフォローしてください。 -S を page_size のアライメントにセットし、通常 2048/4096 は NAND マニュアルに従って。

<!-- cn PDF p.21 -->

##### 3.5.1.4 DHARA画像をオフラインで準備する {#3514-prepare-dhara-images-offline}

<!-- cn PDF p.21 -->

DHARA ツール:

<!-- cn PDF p.21 -->

```text
Usage: ./dhara_utils <file_path> <flash_page_size> <num_blocks>
```

<!-- cn PDF p.21 -->

例:オフライン FAT16 DHARA イメージ、パーティション 504 ブロック、NAND ページのサイズ 2KB:

<!-- cn PDF p.21 -->

```text
mkfs.vfat -F 16 -s 1 -S 2048 fat.img
./rkbin/dhara_utils fat.img 2 504
```

<!-- cn PDF p.21 -->

出力: fat.img.dhara。

<!-- cn PDF p.22 -->

仕切りのサイズについては、パーティションの計画を参照してください。

<!-- cn PDF p.22 -->

### 3.6 テストドライバー {#36-test-driver}

<!-- cn PDF p.22 -->

#### 3.6.1 基本テスト構成 {#361-basic-test-configuration}

<!-- cn PDF p.22 -->

```text
RT-Thread bsp test case  --->
    RT-Thread Common Test case  --->
        [*] Enable BSP Common TEST
        [*]   Enable BSP Common SPINAND TEST (NEW)
```

<!-- cn PDF p.22 -->

成功した構成は、mshでspinand_testを公開します。

<!-- cn PDF p.22 -->

```text
msh />spinand_test
1. spinand_test write <page_addr> <page_num>
2. spinand_test read <page_addr> <page_nun>
3. spinand_test erase <blk_addr>
4. spinand_test erase_all <blk_addr>
5. spinand_test stress <loop>
6. spinand_test bbt
7. spinand_test markbad <blk_addr>
8. spinand_test mini_ftl_test <byte_offset>
9. spinand_test part_list
like:
        spinand_test write 1024 1
        spinand_test read 1024 1
        spinand_test erase 16
        spinand_test erase_all 512
        spinand_test stress 5000
        spinand_test bbt
        spinand_test mini_ftl_test 67108864
        spinand_test part_list
```

<!-- cn PDF p.22 -->

#### 3.6.2 flash_stress_test 読み込み/書き込みのストレス {#362-flash_stress_test-readwrite-stress}

<!-- cn PDF p.22 -->

目的:読み取り/書き込み応力下でのNAND安定性。 10ターゲットデバイスを用意します。 例テスト領域:フラッシュブロックオフセット512ブロック、長さ256フラッシュブロック。

<!-- cn PDF p.22 -->

1. ブートが spinand_test の圧力 5000 512 256 を実行した後、テストを通して中断されていない力を保障します。

<!-- cn PDF p.22 -->

2. 記録テストログ。

<!-- cn PDF p.22 -->

3. デバイスが24時間後に正常に動作しているかどうかを渡す。そうしないと失敗します。

<!-- cn PDF p.23 -->

#### 3.6.3 power_lost_test異常な損失 {#363-power_lost_test-abnormal-power-loss}

<!-- cn PDF p.23 -->

目的: 異常な電力損失に対する堅牢性、特に電池レスNAND製品で頻繁。 対象デバイス10個を用意します。 方法:

<!-- cn PDF p.23 -->

1. コピーワークロードを作成します。

<!-- cn PDF p.23 -->

2. 電源サイクルを2秒に設定します。3秒オフ:約5秒サイクルで8時間、約5760割。各割込み後、デバイスが最大で、ファイルコピー操作を5秒以内に実行できます。

<!-- cn PDF p.23 -->

3. 記録テストログ。

<!-- cn PDF p.23 -->

4. ソースは、24時間後に動作が正常のままである場合、そうでなければ失敗すると言います(上記の8時間の持続時間とこの競合;両方のソース値は保持されます)。異常なパワー損失の参照ソースセクションを参照してください。

<!-- cn PDF p.23 -->

### 3.7 トラブルシューティング {#37-troubleshooting}

<!-- cn PDF p.23 -->

#### 3.7.1 RK2118はNANDによって有効にされると掛けます {#371-rk2118-hangs-with-nand-enabled}

<!-- cn PDF p.23 -->

症状:

<!-- cn PDF p.23 -->

```text
FW data_offset:2048
FW data_size:  195584
FW load_addr:  0x1060800
copy 1090000 20a200 400
hash_256 fail! ret:-1
MemBoot fali!

SoftReset...
```

<!-- cn PDF p.23 -->

XIP を解散しよう:

<!-- cn PDF p.23 -->

```text
diff --git a/bsp/rockchip/rk2118/rtconfig.py b/bsp/rockchip/rk2118/rtconfig.py
index 2b6e696e2b..32b5117513 100644
--- a/bsp/rockchip/rk2118/rtconfig.py
+++ b/bsp/rockchip/rk2118/rtconfig.py
@@ -29,8 +29,8 @@ if os.getenv('RTT_EXEC_PATH'):
 #BUILD = 'debug'
 BUILD = 'release'

-XIP = 'Y'
-#XIP = 'N'
+#XIP = 'Y'
+XIP = 'N'
 if os.getenv('RTT_BUILD_XIP'):
     XIP = os.getenv('RTT_BUILD_XIP').upper()
```

<!-- cn PDF p.24 -->

#### 3.7.2 NANDはRK Firmware.imgの更新をサポートしていません {#372-nand-does-not-support-rk-firmwareimg-updates}

<!-- cn PDF p.24 -->

RK Firmware.imgパッドは、最後のパーティションが空になる可能性がある以外にゼロで未使用のパーティションスペースを未使用にしました。 変更されていない便利な画像では、より大きなパーティションがパディングを大幅に増加させます。 冗長データ全体が単一の更新で実行されます。 NANDは、工場の悪いブロックを可能にし、交換のための無料のパーティションスペースが必要です。 したがって、パッドを入れられた「1つのファームウェア」はNANDと競合します。 1つのパッケージもアンパックされ、唯一の有用なパーパートメントイメージが書かれている必要があります。 プログラマは、単視画像を使用することはできません。

<!-- cn PDF p.24 -->

#### 3.7.3 NANDの電源損失の問題 {#373-nand-power-loss-issues}

<!-- cn PDF p.24 -->

異常な電源オフは正常な決定を迂回し、不安定な電圧でNANDを作動させることができます。消去/プログラムが主に影響されます:消去は数ミリ秒、プログラムの何百マイクロ秒かかります。 3V3装置は通常少なくとも2.7Vを必要としています;マニュアルを参照してください。
2つの障害タイプ:不完全なデータが書かれている; コマンドが不安定な電圧で実行するときのランダムエラー。
不完全なデータ破損からファイルシステム回復が保護されますが、データは失われる可能性があります。 不安定なエラーの場合:
- PMICは、通常、2.91Vの下のCPUをリセットするVCC IOを監視します。これにより、ホストは消去/書き込みを中止します。周辺放電は、1msの動作電圧を維持して、最後の操作を終了する必要があります。
- リセットICは、一般的に2.93Vの下を検出するのと同様に動作します。
- RK NPOR は、VCCIO を監視し、その閾値で CPU をリセットするのと同じくらいです。
バッテリーをバックアップまたは定数のNAND製品。 それ以外のハードウェアを改善し、PMIC / Reset IC / RK NPORはVCC IOを落下させ、CPUを低電圧消去/書き込みコマンドが発生した前にリセットします。

<!-- cn PDF p.25 -->

RK デモボードに続くキャパシタンスを追加して、NAND VCCIO フラッシュは、通常、tBERS (ブロック消去時間) で有効にとどまります。フラッシュ操作中に電力損失を避けます。バックアップ/回復: デュアルファームウェアコピー; 読み取り専用ファイルシステム内の重要なデータ; 損傷した読み取り/書き込みパーティションの回復 そのため、通常の動作または OTA が残っています。
タイミングを検証するには、power_lost_testを実際の製品/ワークロードで実行し、電源損失時にVCC3V3/RESETnをキャプチャします。

<!-- cn PDF p.25 -->

![中国のソース図(p.25)](/docs/rockchip-rtthread-spiflash/assets/cn-p025-figure-01.webp)

*中国語のソース図(p.25)*

<!-- cn PDF p.25 -->

oscilloscopeは、RESETn/Reset-ICトリガー(Y1)、VCC3V3が2V7(Y2)に落ち、ΔY1Y2時間に下がる必要があります。 最小間隔を繰り返して分析します。 RV1106と同様のRKNPOR設計RESETnは内部なので、GPIOが保持した高値と外部プルダウンで近似ています。 CPUリセットはGPIOとプルダウンドライブを無効にします。 それはCPUの回転時間を割く。

<!-- cn PDF p.26 -->

#### 3.7.4 NANDのパワーロスの参照コード {#374-nand-power-loss-reference-code}

<!-- cn PDF p.26 -->

```text
#include <dfs_file.h>

static void readwrite_test(void *param)
{
    int fd, size, len = 2048, loops = 0;
    char *pwrite, *pread;

    pwrite = rt_malloc(len);
    if (!pwrite) {
        rt_kprintf("malloc pwrite failed\n");
        return;
    }
    pread = rt_malloc(len);
    if (!pread) {
        rt_kprintf("malloc pread failed\n");
        rt_free(pwrite);
        return;
    }

    fd = open("/file_stress.txt", O_RDWR | O_CREAT);
    if (fd < 0)
    {
        rt_kprintf("%s open file failed\n", __func__);
        goto err_open;
    }

    while (1) {
        rt_kprintf("file_stress, loops=%d\n", loops);
        rt_memset(pwrite, loops & 0xff, len);

        lseek(fd, 0, SEEK_SET);
        write(fd, pwrite, len);
        lseek(fd, 0, SEEK_SET);
        size = read(fd, pread, len);
        if (size < 0) {
            break;
        }

        if (rt_memcmp(pwrite, pread, len)) {
            rt_kprintf("%s compare failed, %x\n", __func__, pread[0]);
            break;
        }
        loops++;
    }

    close(fd);
err_open:
    rt_free(pread);
    rt_free(pwrite);
}

void file_stress(void)
{
    rt_thread_t thread;

    thread = rt_thread_create("file_stresss",
                              readwrite_test, NULL,
                              2048,
                              21, 20);
    rt_thread_startup(thread);
}
```

{% endraw %}
