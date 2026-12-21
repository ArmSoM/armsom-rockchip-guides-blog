---
title: 完全なRockchipPCIe EPの標準的なカード ガイド:破片は接続します、DMA、記憶および受諾を欠きます
description: 完全なRockchipPCIe EP標準カードガイド:チップは、DMA、メモリ、アクセプタンスを接続します。V3.2.0、RK3588/RK3568/RK1820。
excerpt: 完全なRockchipPCIe EP標準カードガイド:チップは、DMA、メモリ、アクセプタンスを接続します。V3.2.0、RK3588/RK3568/RK1820。
translation_key: 109-rockchip-pcie-ep-standard-card
slug: 109-rockchip-pcie-ep-standard-card
lang: ja
date: '2026-10-23'
author: ArmSoM 編集部 · Rockchip 資料に基づく
category: interfaces
products: []
tags:
- ArmSoM
- Rockchip
- PCIe
- DMA
- RK3588
- RK3568
- RK1820
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

> 図ソースの違い: 英語PDFに埋め込まれたビットマップの中には、中国ラベルが保存されます。そのページ19はバッファフロー図を繰り返しますが、最初の対応する中国語ページ18図ではソフトウェアアーキテクチャを示しています。図はそれぞれ元のものに従います。EN/RU/DEは、英語PDFで埋め込まれた画像を使用し、完全に英語をローカライズしたアートワークではありません。 巨大なページの例は16×32768 kBが、巨大な1048576 kBです。 この矛盾したソースは、認証のためにログを保持しています。

# 完全なRockchipPCIe EPの標準的なカード ガイド:破片は接続します、DMA、記憶および受諾を欠きます

ソースV3.2.0: 44中国語ページと46英語ページ。 バージョン: RK3588 Linux 6.1/5.10、RT-Thread v5.1.x/v4.1.x; RK3568 Linux 6.1/5.10/4.19、RT-Thread v5.1.x/v4.1.x; RK1820 RT-Thread 5.1.x。 RT-Thread は、RK PCIe EP 側のみで実装されます。 これはプラットフォーム参照です。:実際のArmSoMボードのPCIe EP機能、ピン、パワー、クロック、BSPおよびカーネルを確認します。 ベンダーEVBの性能と互換性の結果はArmSoM測定ではありません。 ハードウェア検証は行いません。 中国語は中国語の数字を使用しています。他の言語は英語のオリジナルを使用します。

> ソースの問題は、検証のために保持: R + 2056B は、小さな記憶バーテーブルで前回R + 2560Bを重ねます。 ループバックは、speed_test READMEを参照してください。 Windows CTRL + Lは、サスペンション操作としてリストされています。 Windows 10 2004、ビルド 19042.1052 と eq構成の意味はチェックが必要です。 セキュアブート/署名の設定は、ここで実行されていない操作は、歴史的な開発手順です。

[ArmSoM Docs](https://docs.armsom.org/)・[RockchipLinux](https://github.com/rockchip-linux/kernel)

## 1. . EPカードの概要 {#1-overview-of-ep-card}

RK PCIe EP標準カード開発キットは、RKの「PCIe EPカード」製品フォーム用のソフトウェアおよびハードウェアの包括的な開発パッケージです。RK EPカードデモボード(以下、EPカード)に基づいています。開発キットには、主に以下のものが含まれます:EPカードEPカードのブートスキーム、PCIe関連のハードウェアおよびソフトウェア設計開発のためのクイック操作ガイド、およびOTAアップグレードコンテンツ EPカード基本業務の例の基本的なビジネス EPカード基本カードの基本的なビジネス EPカードの基本カードの基本的なビジネス EPカードの基本的なビジネス EPカードの基本カードの基本的なビジネス

## 2. . EPカード仕様 {#2-ep-card-specifications}

### 2.1 基本仕様 {#21-basic-specifications}

| 主要な破片 | ブートスキーム | SMBus拡張 | 独立時計スキーム |
| --- | --- | --- | --- |
| RK3568 | Flash Bootをサポートし、PCIe Bootをサポートしていません。 | N | SRNSがSRISをサポートしていないサポート |
| RK3588 | Flash Bootをサポートし、PCIe Bootをサポートしていません。 | N | N |
| RK1820 | Flash Boot、Common Boot、EP Boot をサポート | Y | N |

説明: Flash Boot には、: Flash Boot - PCIe Bin と EP Boot ソフトウェアのスキームを統合しました。統合 PCIe Bin ソフトウェアスキームは、PCIe Boot をサポートしていない、PCIe のプロトコルが EP カードが PERST# のリリース後、20ms 内の検出モードに入るべきことを規定する、RC による継続的な検出、交渉、および列挙が続く、最大 100ms までかかることがあります。したがって、SPI をブートする は、一般的なストレージとして、SPI を選択するときに、一般的なストレージを有効にします。

### 2.2 ソフトウェア開発 {#22-software-development}

EPカード開発パッケージは、PCIe製品の機能実証開発パッケージではなく、ワンストップソリューションです。お客様は、PCIeおよびこれに基づいて、PCIeおよび上位層アプリケーション上の二次開発を実行する必要があります。

### 2.3 オペレーティング システム {#23-operating-systems}

EPデバイス:EPカードは、Linux、Android、RTスレッドオペレーティングシステムと互換性があります。 RCデバイス:EPカードは、特定のRCで検証されています。 RCデバイス用のLinuxオペレーティングシステムと互換性があります。 EPカードは、RCデバイス用のWindowsオペレーティングシステムと互換性があり、特定のRCで検証されていますが、基本的な伝送機能のみが実装されています。 他の機能は、Linuxドライバに基づいて開発するために顧客を必要とします。

### 2.4 クロックの要件 {#24-clock-requirements}

EPカードは、同等な参照クロック方式を採用していることが推奨されます。つまり、EPはRCエンドが提供する100M参照クロックを利用しています。RCとEPの両方でRKチップを使用し、独立したクロックスキームをサポートしているEPカードでは、RC&EPの内部100Mクロックを採用することで、外部クロックジェネレータやクロックバッファチップの必要がなくなります。

### 2.5 PCIデバイスID {#25-pci-device-id}

RK PCIe EP カードのデフォルトIDはRKカスタムデバイスIDです。サードパーティの開発者にとって、次の要件が適用されます: 内部使用デバイス:デバイスがクローズされた環境でのみ使用される場合、RK PCIeの既存のVIDを使用できます。外部デバイス:デバイスが販売または公開使用のためにいる場合は、PCI-SIGからVIDを自分で申請する必要があります。

### 2.6 ホットスワップ {#26-hot-swapping}

RK PCIeエンドポイントカードはホットスワップをサポートしていません。

### 2.7補助信号 {#27-auxiliary-signals}

| 補助信号 | 機能 | 標準EPソリューション | RKの破片相互接続独立した電源の解決 |
| --- | --- | --- | --- |
| 広報担当 | N |  |  |
| パースト# | GPIO入力 | 必須、システムリセットに接続、ボードのフルリセット | 必須、GPIO入力、ソフトウェアリセット、dtsリセット-gpiosの設定。 |
| クレック# | 機能入力 | オプションで、ASPM L1SS の電力管理を拡張するために使用されて、まだ実装されていないが、明確な要求が無関係に残ることができるかどうかを予約することを推薦しました | オプションで、ASPM L1SS の電力管理を拡張するために使用されて、まだ実装されていないが、明確な要求が無関係に残ることができるかどうかを予約することを推薦しました |
| JTAG | N |  |  |
| シンバス | N |  |  |
| ウィーク | GPIO の出力 | 必須、睡眠の目覚め機能を拡張して下さい、まだ導入されていなかったり、予約することを推薦しました | 必須、睡眠の目覚め機能を拡張して下さい、dtsの目覚め- gpiosを構成して下さい; |
| +3.3Vaux(オプション) | N |  |  |

説明: RKチップは独立した電源スキームを相互接続するシナリオには、一方の端が電力を低下させる、IO保護を行うことが推奨されます。 1つの端が電力を低下させ、他のエンドIOが出力し続けているときに、電圧/電流噴射の危険性を防ぐことができます。 GPIO機能を持つピンは、任意のピンをサポートし、制限なし、PicciterricIe機能として構成されてはいけません。 FUNCTIONと補助信号は、対応する機能ピンを選択する必要があります。 標準EPスキームSTREFESESESESEは、RCSEPESの調整をリセットするために、RC#をリセットします。 注:RCのPERSTはPPの強いドライブであり、EPのPMICはDCのPERSTが3.3Vか1.8Vであるかどうかに関係なく、ODピンです、回路変換を通してEPの側面のRESET_Lを運転する必要があります。

### 2.8 性能の指定 {#28-performance-specifications}

ユーザーは、PCIe転送帯域幅要件、データフローの方向(RC / EP単方向)を明らかに理解する必要がありますか? 双方向?)、フラグメンテーション制御フロー/大ブロックのデータフローがあるかどうか。 chips_connect開発パッケージの上限性能を理解するために「測定されたパフォーマンス」セクションをお読みください。 「パフォーマンス\|ユーザースペーステストデモ - pcie_speed_test」セクションで、異なるブロックサイズの転送帯域幅を理解します。

## 3. . EPカード操作ガイド {#3-ep-card-operation-guide}

### 3.1 環境準備 {#31-environment-preparation}

EPカードは、一般的なRCとRK RCとの接続をサポートしており、両シナリオの基本的な機能検証について簡潔に説明しています。

#### 3.1.1 ハードウェア環境 {#311-hardware-environment}

RK3588 EP板(標準カード)はRK3588 RCの参照ハードウェア環境とインターフェイスします:RK3588-EVB1-V10は送電線、シリアル ケーブル、USBにタイプCファームウェアのダウンロード ケーブル、HDMIの出力ケーブル(HDMI_OUT0に接続)EPを接続します:RK3588-EVB4-V11RCは電源、直接電源を提供しません、RCは、電源を提供します 電源ケーブルを別々に使用し、熱プラグはサポートされていません。RCの電源をかける前に接続します。 RK3588 EP板(標準カード)一般RCとのインターフェイス:PC EP:RK3588-EVB4-V11 RCは直接電源、必要な別の電源ケーブルを提供しません、熱プラグはサポートされません、RCで動力を与えられる前に接続します。 RK3588の破片の相互接続の独立した電源の化学参照ハードウェア環境RC:RK3588-EVB1-V10は送電線、シリアル ケーブル、USBにタイプCファームウェアのダウンロード ケーブル、HDMIの出力ケーブル(HDMI_OUT0に接続)EPを接続します:RK3588-EVB4-V12 EP板は独立して、R8114 R2005 は人口が減りません

PERST#、WAKE#信号を接続し、GPIOsとして使用することが必要です 電源ケーブル、シリアルケーブル、USB-to-Type-Cファームウェアのダウンロードケーブル

#### 3.1.2 ソフトウェア環境 {#312-software-environment}

チップで必要なローダー、uboot、ブート、ファイルシステムがリリースパッケージのイメージディレクトリから入手できます。これらのイメージファイルが配置されています。フラッシュブート - 統合されたPCIeビンソフトウェアソリューションは、例えばRK3588 EPボードをとります。以下のタブにブートファイルが表示されます。

| アイテム | ファイル名 | 説明 |
| --- | --- | --- |
| RC(一般的なRCインターフェースでは不要) | rk3588-update-rc-evb7-v11.img | フラッシュをRCフラッシュに |
| EP | rk3588-update-ep-evb4-v11.img | EPフラッシュにフラッシュ |

注: update.img ファイルは MiniLoaderAll.bin、uboot.img、boot.img、rootfs.img および他のファイルを含んでいます。 フラッシュブート - 統合された PCIe ビンおよび EP ブート ソフトウェア ソリューション RK3588 EP ボードを例として捉え、ブートファイルは下記の表に示されます。

| アイテム | ファイル名 | 説明 |
| --- | --- | --- |
| RC(一般的なRCインターフェースでは不要) | rk3588-update-rc-evb7-v11.img | フラッシュをRCフラッシュに |
| EP | RK3588_MiniLoaderAll.bin | EPフラッシュにフラッシュ |
| EP | pcie_idb.img | EPフラッシュにフラッシュ |
| EP | normal_idb.img | EPフラッシュにフラッシュ |
| EP | uboot.img | PCIE 経由で RC で EP DDR メモリにインポート |
| EP | boot.img (カーネル+rootfsを含む) | PCIE 経由で RC で EP DDR メモリにインポート |

注:RCでは、PCIE経由でファームウェアをEPにダウンロードするには、機能検証手順の次のセクションを参照してください。

### 3.2 機能検証 {#32-functional-verification}

PCIe EP の機能検証のためのサンプルコードは、EP および RC で使用されるサンプルコード、カプセル化されたメッセージ通信コード、およびカプセル化されたデータ通信コードを含む SDK リリースパッケージの例ディレクトリにあります。

#### 3.2.1 Linux RCの {#321-linux-rc}

一般的なRC機能検証に必要なビンとリソースは、画像ディレクトリに保存され、手動でRCプラットフォームにコピーする必要があります(X86プラットフォームのみ)。 RK RCリソースは、追加の操作なしでファームウェアのルートディレクトリに直接パッケージされます。 ハードウェアおよびソフトウェア環境の準備後、完全なPCIE機能性検証を実行する手順は次のとおりです。 EPカードにファームウェアをダウンロードする必要がない場合は、最初のポイントを直接スキップできます。

1. RCはPCIEステップ1でファームウェアをEPにダウンロードします。EPカードのシリアルポートバウドレートは1500000(RCバウドレートも1500000)です。シリアルポートを接続した後、EPとRCの間のPCIEリンクが正常に動作し、ファームウェアを送信するためにRCを待っていることを示します。

```text
U-Boot SPL 2017.09-g614fe864bf-dirty #xyp (Apr 20 2023 - 11:19:22)
RKEP: 191277 - Link ready! Waiting RC to download Firmware:
RKEP: 191723 - Download uboot.img  to BAR2+0
RKEP: 192068 - Download boot.img   to BAR2+0x400000
RKEP: 192466 - Send CMD_LOADER_RUN to BAR0+0x400
RKEP: 1092850 - Waiting for FW, CMD: 0
RKEP: 2093146 - Waiting for FW, CMD: 0
RKEP: 3093443 - Waiting for FW, CMD: 0
RKEP: 4093740 - Waiting for FW, CMD: 0
RKEP: 5094036 - Waiting for FW, CMD: 0
```

注:EPカードが直接システムに入った場合、フラッシュは完全なファームウェアが含まれていることを意味します。マスクロームの下のpcie_idb.imgとnormal_idb.imgを書き換えてください。 ステップ2。 ./pcie_download_test_rc 0 ./uboot.img ./boot.imgをRC側で実行して、RCとEPの間のデータ転送を開始します。 ファームウェアは、DMA経由でEPカードの指定されたメモリアドレスに移動し、起動指示がDDRを介してEPブートを許可するように送信されます。 この時点で、EPカードは通常のブートログを印刷し、システムを入力します。 注:RC側でアプリケーションを実行したときに例外が発生した場合は、問題のトラブルシューティングに例/pcie_download_test / READMEを参照してください。

2. ビデオ解読プレビューサンプルステップ1。 EPカードのシリアルポートバウドレートは1500000(RCバウドレートも1500000です)です。 シリアルポートを接続した後、lspci -vvv\|grep 356aとls /dev/pcie-rkep*を実行して、EPカードが認識され、RCドライバは通常ロードされます。

```text
[root@RK3588:/userdata]# lspci -vvv |grep 356a
01:00.0 Processing accelerators: Rockchip Electronics Co., Ltd Device 356a (rev 01)
[root@RK3588:/userdata]# ls /dev/pcie-rkep*
/dev/pcie-rkep0000:01:00.0
```

ステップ2。 EPカードが正常にシステムに入ると、ターミナルは次のログを印刷し、ブロックされ、RCアプリケーションを起動するのを待っています。

```text
00:00:05.330 I [cmp_pcie_ep: cc_cmp_pcie_device: 390] rk pcie version: v3.0.0 - 2024-12-11
00:00:05.330 D [chipscon: cc_kernel_api_prob: 398] open rkep: /dev/pcie_ep Success.
00:00:05.330 D [chipscon: cc_kernel_api_prob: 403] probe pcie_rkep, fd = 3
00:00:05.330 I [core_pcie_ep: cc_core_pcie_dev_i: 53] bar0 size=0x400000
00:00:05.330 I [core_pcie_ep: cc_core_pcie_dev_i: 53] bar2 size=0x4000000
00:00:05.330 I [core_pcie_ep: cc_core_pcie_dev_i: 53] bar4 size=0x100000
00:00:05.330 E [chipscon: cc_kernel_api_reso: 141] cc_kernel_api_resource_mmap mmap failed, size=0, err=Invalid argument
00:00:05.330 E [core_pcie_ep: cc_core_pcie_dev_i: 73] no bar1
00:00:05.330 E [chipscon: cc_kernel_api_reso: 141] cc_kernel_api_resource_mmap mmap failed, size=0, err=Invalid argument
00:00:05.330 E [core_pcie_ep: cc_core_pcie_dev_i: 86] no bar5
00:00:05.330 I [pcie_dma: cc_core_pcie_dma_i: 590]  - id=ffffffff
00:00:05.330 I [pcie_dma: cc_core_pcie_dma_i: 600]  - id=356a1d87
00:00:05.330 I [pcie_dma: cc_core_pcie_dma_i: 609]  - magic=524b4550, ver=1
......
00:00:05.331 D [cmp_pcie_ep: pcie_task_ep_msg_t: 264]  start
00:00:05.331 D [cmp_pcie_ep: stream_speed_threa: 352] stream_speed_thread tart
```

ステップ3。 ユーザーの層記憶構成セクションを参照して、RCシステム用のメモリを設定します。 ステップ4. EPカードでハンシャクを完了し、それらの間でデータを転送を開始するために、RCの次の手順を実行します。 一般的なRC: ./pcie_video_test_rc ./output1.h264 36 704 576 0 1 RK RC: pcie_video_test_rc /root/output1.h264 36 704 576 0 1 この時点では、RCを出力するRCFは、RCFを出力するドライバが出力されるようにします。 GUIは、RCFを出力する際は、RCFを出力します。 サンプルプログラムを停止する必要がある場合は、関連するビジネスを破壊し、プログラムを終了するためにEPカードにメッセージを送信するRCアプリケーションでEnterキーを押すことができます。 EPカードは、関連するビジネスを破壊し、メッセージを受信した後にプログラムを終了します。 通常のビジネス出口プロセスが必要です。 そうでなければ、EPカードビジネスは終了しません。次の実行中の異常な操作につながる。 注意:

EP 側アプリケーションは、起動時にセルフスタートとループ開始にデフォルトです。他のテストプログラムを実行する必要がある場合は、ブートスクリプトで現在のテストをコメントし、RC と EP を再起動する必要があります。 /etc/init.d/S99_pcie_ep.sh を修正し、次のコードをコメントアウトします。

```text
while true;
do
    cd /
    pcie_video_test_ep 1
done &
```

#### 3.2.2 WindowsのRC {#322-windows-rc}

Windows RCはWindows 10版2004の下のサポート システムだけを支えるドライバーを提供します。 より高バージョンのシステムは、ドライバーコンパイル環境を構築して、ドライバーを自分でコンパイルする必要があります。 建物のWindowsのドライバーの環境セクションを参照して、システム版およびドライバーの署名的な執行ステップを分解することだけに焦点を合わせるテスト環境をセットアップして下さい。 システム環境確認後、EPカードと電源をPCに差し込みます。 デバイスマネージャのPCIデバイスを右クリックし、「ドライバを更新」→「ドライバソフトウェア用のコンピュータをブラウズ」→提供したドライバディレクトリ(Win-Driver-RC)→「ドライバをインストールします。 インストール後、デバイスマネージャのrk35xxアクセラレータカードデバイス用のRockchipRC PCIEドライバを見ることができます。 管理者権限でテストツールを実行します。 ツールは、ファームウェアのダウンロード、速度テスト、ビデオデコードオブジェクト検出テストをサポートする、下記の図に示されています。 ツールがエラーを報告する場合は、一般的な問題処理セクションを参照してください。

![オリジナル技術図、ページ13](/assets/localized/figures/en/de376f90c20c23af3931.webp)

※オリジナル技術図、13ページ*

ハードウェアとソフトウェア環境を準備した後、PCIE機能の検証を実行する手順は次のとおりです。 EPカードにファームウェアをダウンロードする必要がない場合は、最初のポイントを直接スキップできます。

1. RCはPCIEによってEPにファームウェアをダウンロードします

ステップ1。 EPカードのシリアルポートバウドレートは1500000(RCバウドレートも1500000です)です。 シリアルポートを接続した後、EPとRCの間のPCIEリンクが成功し、ファームウェアを送信します。

```text
U-Boot SPL 2017.09-g614fe864bf-dirty #xyp (Apr 20 2023 - 11:19:22)
RKEP: 191277 - Link ready! Waiting RC to download Firmware:
RKEP: 191723 - Download uboot.img  to BAR2+0
RKEP: 192068 - Download boot.img   to BAR2+0x400000
RKEP: 192466 - Send CMD_LOADER_RUN to BAR0+0x400
RKEP: 1092850 - Waiting for FW, CMD: 0
RKEP: 2093146 - Waiting for FW, CMD: 0
RKEP: 3093443 - Waiting for FW, CMD: 0
RKEP: 4093740 - Waiting for FW, CMD: 0
RKEP: 5094036 - Waiting for FW, CMD: 0
```

注:EPカードが直接システムに入った場合、フラッシュは完全なファームウェアを含むことを意味します。マスクロームでpcie_idb.imgとnormal_idb.imgを書き換えてください。 ステップ2. ubootをロードし、ファームウェアを起動するツールを開き、ファームウェアのダウンロードをクリックします。 このツールは、ファームウェアをDMAを介してEPカードの指定されたメモリアドレスに転送し、その後、DDRを介してEPブートを許可するためのスタート命令を送信します。 この時点で、EPカードは、通常のブートカードがログに入力し、ログを入力します。

2. ビデオ解読プレビューテストステップ1:EPカードが正常にシステムに入ると、ターミナルは次のログを印刷し、ブロックされ、RCアプリケーションを起動するのを待っています。

```text
00:00:05.330 I [cmp_pcie_ep: cc_cmp_pcie_device: 390] rk pcie version: v3.0.0 - 2024-12-11
00:00:05.330 D [chipscon: cc_kernel_api_prob: 398] open rkep: /dev/pcie_ep Success.
00:00:05.330 D [chipscon: cc_kernel_api_prob: 403] probe pcie_rkep, fd = 3
00:00:05.330 I [core_pcie_ep: cc_core_pcie_dev_i: 53] bar0 size=0x400000
00:00:05.330 I [core_pcie_ep: cc_core_pcie_dev_i: 53] bar2 size=0x4000000
00:00:05.330 I [core_pcie_ep: cc_core_pcie_dev_i: 53] bar4 size=0x100000
00:00:05.330 E [chipscon: cc_kernel_api_reso: 141] cc_kernel_api_resource_mmap mmap failed, size=0, err=Invalid argument
00:00:05.330 E [core_pcie_ep: cc_core_pcie_dev_i: 73] no bar1
00:00:05.330 E [chipscon: cc_kernel_api_reso: 141] cc_kernel_api_resource_mmap mmap failed, size=0, err=Invalid argument
00:00:05.330 E [core_pcie_ep: cc_core_pcie_dev_i: 86] no bar5
00:00:05.330 I [pcie_dma: cc_core_pcie_dma_i: 590]  - id=ffffffff
00:00:05.330 I [pcie_dma: cc_core_pcie_dma_i: 600]  - id=356a1d87
00:00:05.330 I [pcie_dma: cc_core_pcie_dma_i: 609]  - magic=524b4550, ver=1
......
00:00:05.331 D [cmp_pcie_ep: pcie_task_ep_msg_t: 264]  start
00:00:05.331 D [cmp_pcie_ep: stream_speed_threa: 352] stream_speed_thread tart
```

ステップ2:テストクリップをツールディレクトリにコピーし、それを出力1.h264に名前を変更します。 現在のツールは、テストクリップをh264生ストリームとして固定します。 テスト時間を設定し、ビデオテストボタンをクリックし、テストを実行します。 次のようにテスト画面:

![オリジナル技術図、ページ15](/assets/localized/figures/en/4fde2f3591660b080af1.webp)

*オリジナル技術図、ページ15*

### 3.3測定性能 {#33-measured-performance}

PCIE EP転送性能

| EP | RC | ハードウェア構成 | シナリオ | 最高の転送速度 |
| --- | --- | --- | --- | --- |
| RK3588 | RK3588 | PCIE 3.0x4レーン | EPは、RCにデータを書き込みます | 2.95GB/s |
|  |  |  | EPはRCからデータを読みます | 1.8GB/s |
|  |  |  | EP RCによる同時読解/書き込み | 1.6GB/s のそれぞれ |
| RK3588 | RK3588 (RC DMA の使用を有効にして下さい) | PCIE 3.0x4レーン | EPは、RCにデータを書き込みます | 2.95GB/s |
|  |  |  | EPはRCからデータを読みます | 2.95GB/s |
|  |  |  | EP RCによる同時読解/書き込み | 2.85GB/s のそれぞれ |
|  | X86 | PCIE 3.0x4レーン | EPは、RCにデータを書き込みます | 2.9GB/s |
|  |  |  | EPはRCからデータを読みます | 2.5GB/s |
|  |  |  | EP RCによる同時読解/書き込み | 2.4GB/s のそれぞれ |
|  | ウィンドウズ | PCIE 3.0x4レーン | EPは、RCにデータを書き込みます | 650MB/s |
|  |  |  | EPはRCからデータを読みます | 700MB/s |
|  |  |  | EP RCによる同時読解/書き込み | 320MB/s のそれぞれ |

パフォーマンスは引き続き最適化されます。Windowsは現在、チェーンDMAテストをサポートしていないため、メモリ構造により転送速度が大幅に影響されます。連続したメモリの大きなブロックでより高いレートが達成されます。

### 3.4 サンプルのコンパイル {#34-compilation-of-samples}

各サンプルのコンパイルと使用説明書については、例/*/README を参照してください。

## 4. . EPカード事業基本 {#4-ep-card-business-basics}

### 4.1 原則紹介 {#41-principle-introduction}

EPカード事業は、主に、PCIeリンクを介してプロセッサによって処理されるソースデータとターゲットデータを上流と下流の間の転送を含みます。 主なリソースは次のとおりです。 RC Sideは、オープンソースの標準的なライブラリlibpciを通じてPCIe EPデバイスを操作します。 pcie-rkepドライバーで完了:BARマッピングは、制御フロー転送方法として推奨されるDMA転送、データブロック転送方法として推奨されるMSIの中断を処理する、ユーザー層が積極的に対応率の増加を待ちに投票するが、複数のハンドシェイクを関与する、リアルタイムパフォーマンスは平均的なトリガーELBI割込みです。複数の処理のためのDMAメモリサポートを適用します。これは、多数のpcie_speed_testルーチンEPサイドコンプリートの動作をサポートしているなど、pcie_ep70017 ドライバー: デフォルトクラス ID 0x1200 (処理アクセラレータ) BAR インバウンド 物理的なアドレス スペース マッピング DMA 転送送信 MSI 中断ハンドル ELBI 割り込み, ユーザ層は積極的に応答速度の増加を待つためにポーリングします。, しかし、複数のハンドシェイクを関与, リアルタイムのパフォーマンスは、VDEC などのマルチスレッド ハードウェアリソースのための平均的なサポート, VEGA, GPU, NPU は、Rockit または Rockit を介してユーザー層で呼び出すことができます。 ライヴ

## 5. .. チップの接続入門 {#5-introduction-to-chips-connect}

### 5.1 原則の紹介 {#51-principle-introduction}

Chips Connect 開発キットは、EP カードビジネス基盤に基づいて構築されたユーザーレベルの開発キットで、主にRC、EP アップリンク、下り回線データ伝送、メッセージ通知などの一般的な機能のためのインターフェイスリファレンスを提供します。また、参照のための典型的なビジネスシナリオを構築しながら、メッセージ通知。 BAR Space Allocation(一般的なプラットフォーム)十分なメモリ割り当てを備えた一般的なスキームについては、SPLとカーネルステージ中のバースペースの割り当て:

| スペース | 開始アドレス | エンドアドレス | 機能 |
| --- | --- | --- | --- |
| BAR0 | 0 | 4KB | EP予約スペース、ドライババージョン情報、割込み状況など |
|  | 12KB | 16KB | DEBUG機能関連構成情報 |
|  | 16KB | 128KB | EPデバイスの状態情報。 |
|  | 128KB | 1M | ユーザー定義 |
|  | 1M | 4M | フレームワークコマンドのインタラクションとバフ管理。 |
| BAR1 (禁止) | 0 | 1MB | ユーザー定義、"BAR サイズ設定" セクションを参照できるようにする方法。 |
| BAR2 (BAR2/3棒修理) | 0 | 64MB | RC DMA の使用。 |
| BAR4 | 0 | 4MB | DMA の操作に使用するワイヤーで縛られた登録区域。 |
| BAR5 (禁止) | 0 | 1MB | ユーザー定義、"BAR サイズ設定" セクションを参照できるようにする方法。 |

説明: EP エンド バー ユーザー定義のスペースは、二次開発拡張に使用できます。バー スペースの残りの部分は、たとえば、ビジネス コードに必要なスペースです。例えば、デフォルトでは BAR1 が無効になっています。すべてのスペースはユーザー定義で、有効化すると、制御フローに使用されます。 BAR5 はデフォルトで無効になっています。すべてのスペースはユーザー定義であり、有効にすると、制御フローに使用されます。 CPU アドレスの EP エンドバーは、 "BAR 設定" と "BAR のデフォルトで固定されます。

スペース配分(記憶に制約されたプラットフォーム) メモリ割り当てがきつく、SPLとカーネルステージのバースペース割り当ての特別なスキーム:

| スペース | 開始アドレス | エンドアドレス | 機能 |
| --- | --- | --- | --- |
| BAR0 | 0 | 予約済み | 保存スペース、デフォルトは0です。 |
|  | R | R+2048B | EP予約スペース、ドライババージョン情報、割込み状況など |
|  | R+2048B | R+2560B | DEBUG機能関連構成情報 |
|  | R+2056B | R+3072B | EPデバイスの状態情報。 |
|  | R+3072B | R+4KB | ユーザー定義 |
|  | R+4KB | R+64KB | フレームワークコマンドのインタラクションとバフ管理。 |
| BAR1 (禁止) |  | 1MB | ユーザー定義、"BAR サイズ設定" セクションを参照できるようにする方法。 |
| BAR2 (BAR2/3棒修理) | 0 | 64MB | RC DMA の使用。 |
| BAR4 | 0 | 4MB | DMA の操作に使用するワイヤーで縛られた登録区域。 |
| BAR5 (禁止) | 0 | 1MB | ユーザー定義、"BAR サイズ設定" セクションを参照できるようにする方法。 |

説明: スペースを予約: BARの最小アライメントは1MBであり、通常はマッピング用の1MBのメモリを適用する必要があります。ただし、メモリが不足している環境では、予約処理が許可され、チップはビジネスが予約されたメモリを使用するのを接続します。 EPエンドバーユーザー定義のスペースは、二次開発拡張に使用できるため、BARスペースの残りの部分は、たとえば、ビジネスコードに必要なスペースです。BAR1はデフォルトで無効になっています。すべてのスペースはユーザー定義であり、有効にすると、制御フローに使用されます。 BAR5はデフォルトでは無効になっていますが、すべてのスペースはユーザー定義であり、有効にすると、制御フローに使用されます。 EP エンドバーのインバウンド CPU アドレスは、デフォルトで「BAR マッピング設定」で固定され、RC のエンドの動的調整をサポートしています。

### 5.2 PCIe転送システムアーキテクチャ {#52-pcie-transfer-system-architecture}

PCIE RCとEPシステムブロック図

![オリジナル技術図、ページ 19](/assets/localized/figures/en/f60bbf1ac0885d264cf8.webp)

*オリジナルテクニカルフィギュア、19ページ*

### 5.3 BUFF管理体制とデータ転送 {#53-buff-management-structure-and-data-transfer}

BUFF 管理

![オリジナル技術図、ページ 19](/assets/localized/figures/en/75d227be36faf1d3eedf.webp)

*オリジナルテクニカルフィギュア、19ページ*

初期化のRCの視点から、完全な読み取り書き込みプロセスまでを解説します。

#### 5.3.1 初期化フェーズ {#531-initialization-phase}

主に2つのタスクを実行します。

1. VENDOR_ID、DEVICE_ID、バスアドレスに基づいて対応するPCIeデバイスを初期化します。内部的には、libpciインターフェイスを介してシステムPCIeデバイスを繰り返して、BARスペースをアプリケーションレイヤーにマッピングすることで主に達成されます。 rk_pcie_device_initインターフェイスは、デバイスを初期化するために異なるデバイスIDで繰り返される。

2. rk_pcie_task_create を呼び出して、メモリと BUFF ステータスの初期化のためのタスクを作成します。 BUFFの数値とサイズは、pcie_task_attr_st構造を指示して設定できます。 設定情報は、BAR0 空間を介してEPデバイスに渡され、EPデバイスが完成するまで待ちます。

初期化。 EP はタスク作成メッセージを EP から取得します。 rk_pcie_get_task_msg タスクの初期化を呼び出し、両側間の初期化設定の相互作用を促進します。 コンパイル設定情報に基づいてRC-sideアプリケーション、メモリを割り当てる巨大なページ/ RKEP/RKDRMメソッドを選択します。 各EPカードデバイスは、RC側で対応する/dev/pcie-rkep*ノードを生成し、別の連続した大きなメモリを割り当てます(有効化されるように構成が必要)。 EPは設定情報を受信した後、BUFFステータスを初期化し、インターフェイスを物理的に強制的なメモリに適用し、メモリ割り当て用のHigpage/RKDRMメソッドをサポートしました。 RCとEPのBUFF情報は、最終的に特定の領域に割り当てられます BAR0 BUFFステータス管理に用いられる。

```text
#define VENDOR_ID                   0x1d87
#define DEVICE_ID                   0x356a

struct pcie_dev_bus dev_bus;
int ret;
//获取系统匹配的PCI设备总线地址
ret = rk_pcie_get_pci_bus_addresses(VENDOR_ID, DEVICE_ID, &rc_ctx.dev_bus);
if (ret != 0) {
    printf("get pci bus address fail\n");
    return -1;
}

printf("ep dev max num : %d\n", rc_ctx.dev_bus.dev_max_num);
if (rc_ctx.dev_bus.dev_max_num == 0) {
    printf("no ep device, exit ... \n");
} else {
    rc_ctx.dev_attr.using_rc_dma = 0;
    rc_ctx.dev_attr.rc_dma_chn = 0;
    rc_ctx.dev_attr.enable_speed = 1;
    rc_ctx.dev_attr.vendor_id = VENDOR_ID;
    rc_ctx.dev_attr.device_id = DEVICE_ID;
    rc_ctx.dev_attr.use_dma_only_in_rc = 0;
    rc_ctx.dev_attr.mem_type = E_MEM_TYPE_HUGEPAGE;
    memcpy(rc_ctx.dev_attr.pci_bus_address, pci_bus_address, strlen(pci_bus_address));

    //选择第⼀个匹配设备初始化
    rc_ctx.rk_handle = rk_pcie_device_init(&rc_ctx.dev_attr);
    //获取EP设备模式
    rk_pcie_get_ep_mode(rc_ctx.rk_handle, &rc_ctx.devmode);
    printf("ep device init, dev mode: %d, submode: %d\n", rc_ctx.devmode.mode,
rc_ctx.devmode.submode);
}
```

#### 5.3.2 データ送信 {#532-sending-data}

データを3つのステップに分けることができます。

1. 利用可能なBUFFERがある場合に確認してください。

2. 利用可能なBUFFERを入手して、データをそれに書き込む。

3. BUFFERをもう一方の端に送ります。 BUFFERの送信を例にすると、設定send_buff_num = 5を初期化すると、システム内のほとんどの5つのBUFFERが送信できるということがわかります。 送信者は、利用可能なBUFFERを取得するインターフェイスを呼び出し、その後、BUFFERの物理的なアドレスと仮想アドレスにアクセスすることができます。また、BUFFERのサイズは、pcie_buff_nodeを指示するプロパティを介して、 . その後、業務を遂行することができます。 最後に、送信インターフェイスは、BUFFERデータを他の端に送信するために呼び出されます。 送信インターフェイスの内側では、まず、物理メモリが最新のデータを含んでいることを確実にするために、BUFFERのキャッシュを洗い流し、DMAインターフェイスを呼び出してデータを他の端に転送します。 DMA が転送するデータのサイズは、BUFFER のサイズを上回らないノード->size です。 ※ 上記以外の端に送信されたBUFFERは、再度利用できる前に他の端から解放される必要があります。 一方の端が解放しない場合は、プロセス全体がブロックされます。 rk_pcie_get_buffは一時的にブロックモードをサポートしていませんので、ループで待機するためにスリープを呼び出す必要があります。

```text
struct pcie_buff_node *node = rk_pcie_get_buff(rk_handle, E_SEND);
if(node) {
    node->size = rk_pcie_get_buff_max_size(rk_handle, E_SEND);
    //操作buff 写⼊数据
    rk_pcie_send_buff(ctx->rk_handle, node);
} else {
    usleep(1000);
}
```

RC EP 原則にデータを送信:

![オリジナル技術図、ページ 22](/docs/rockchip-pcie-ep-standard-card/assets/en-p022-vector-01.webp)

※オリジナル技術図、22ページ*

EPはRCの原則にデータを送信:

![オリジナル技術図、ページ 23](/docs/rockchip-pcie-ep-standard-card/assets/en-p023-vector-02.webp)

*オリジナルテクニカルフィギュア、23ページ*

#### 5.3.3 データの受信 {#533-receiving-data}

データを3つのステップに分けることができます。

1. 利用可能なBUFFERがある場合に確認してください。

2. 利用可能なBUFFERを取得し、データを読み込みます。

3. BUFFER リリース。BUFFER と BUFFER の受信は、内部実装が似ています。システム内の BUFFER の数は、recv_buff_num の初期化に基づいて構成されています。特定の動作は、データを送信するセクションで参照することができます。BUFFER の利用可能なデータのサイズは、node->size です。

```text
struct pcie_buff_node *node = rk_pcie_get_buff(rk_handle, E_RECV);
if(node) {
    //操作buff 读取数据
    rk_pcie_release_buff(rk_handle, node);
} else {
    usleep(1000);
}
```

EPデータ受信原則:

![オリジナル技術図、24ページ](/docs/rockchip-pcie-ep-standard-card/assets/en-p024-vector-03.webp)

※オリジナル技術図、ページ24*

RCデータ受信原則:

![オリジナル技術図、24ページ](/docs/rockchip-pcie-ep-standard-card/assets/en-p024-vector-04.webp)

※オリジナル技術図、ページ24*

#### 5.3.4 BUFF の設定 {#534-buff-configuration}

1. BUFF 設定 RC to EP 伝送 デコードカードのシナリオで, RC の端は、EP に生中継を送ります, チャネルごとの比較的低いデータ量. 4KB*ビデオ チャネルの BUFF サイズが割り当てることができます。. 各ビデオ ストリームは転送ごとに 4KB のサイズを送信します。, 各伝送がデータを更新することができ、PCIe 帯域幅を無駄にするためにデータ ボリュームがあまり小さいことを保証する. 少なくとも BUFF の回転数を増加させる必要があります。. BUFF は、少なくとも 3 FF の回転数を増加させる必要があります。.

2. EPからRC伝送へのBUFF構成。通常、EPからRCに送信されたデータは、一般的には、1080pの単フレームがYUV422データにデコードされるように、サイズで約3MBであるように、より大きい、デコードされたデータとして、通常、デコードされたデータを1または2チャネルに転送するような、より大きいデータです。単一のバグは、サイズで3MB-6MBに設定することができます。 回転には複数のBUFFが必要であるため、メモリ容量が多すぎるため、シングルBUFFは設定されすぎないようにするべきではありません。

### 5.4 ユーザーレベルのメモリ構成 {#54-user-level-memory-configuration}

RC と EP は、RC 側でさまざまなメモリ割り当て方法をサポートしています。

1. pcie-rkepドライバーによるメモリ割り当て、SDKはmmapマッピングで取得します。設定を有効にします:CONFIG_PCIE_FUNC_RKEP_USERPAGES=y(デフォルトでは無効) メモリサイズを変更します。 ドライバーのpcie-rkep.cのマクロRKEP_USER_MEM_SIZEを修正します(デフォルトは64Mです)

2. 大容量の大容量メモリ割り当て(Recommended method)

3. DRMドライバーによるメモリ割り当て、dts の CMA の事前割り当てを必要とする。 デバイスツリーのDMAメモリサイズを変更:arch/arm64/boot/dts/rockchip/rk3588-linux.dtsi

```text
@@ -71,7 +71,7 @@ reserved-memory {
cma {
    compatible = "shared-dma-pool";
    reusable;
    reg = <0x0 0x50000000 0x0 0x10000000>; //从地址0x50000000开始256MB⼤⼩
    linux,cma-default;
};
```

4. ユーザがデータバッファを管理するDummyメソッドは、データバッファを割り当てることなく、回転ノードのみを管理します。 現在、Windowsシステムのみ対応しています。 EPの側面:

1. DRMドライバーによるメモリ割り当て、dts の CMA の事前割り当てを必要とする。 デバイスツリーのDMAメモリサイズを変更:arch/arm64/boot/dts/rockchip/rk3588-linux.dtsi

```text
@@ -71,7 +71,7 @@ reserved-memory {
cma {
    compatible = "shared-dma-pool";
    reusable;
    reg = <0x0 0x50000000 0x0 0x10000000>; //从地址0x50000000开始256MB⼤⼩
    linux,cma-default;
};
```

2. メモリ割り当ては、タスクの初期化中に属性によって指定できます。RC 側: E_MEM_TYPE_HUGEPAGE/E_MEM_TYPE_RKDRM/E_MEM_TYPE_RKEP EP 側: E_MEM_TYPE_HUGEPAGE/E_MEM_TYPE_RKDRM Note: 巨大なページを用いた割り当てには、システム構成が必要です。これは、巨大なページセクションを参照することで設定できます。

### 5.5 ユーザーレベルのドライバーの利点 {#55-advantages-of-user-level-driver}

PCIeのデータ転送サービスドライバーをユーザーレベルに高度化する主な検討は、使用状況を容易にし、パフォーマンスを最適化することです。 使用法の側面:PCIeデバイスドライバに基づいて、さまざまなプラットフォーム間でポータビリティを促進します。 アプリケーションとの直接統合を促進し、RKが提供するロックインターフェイスまたはサードパーティのgstreamerインターフェイスへの直接呼び出しを可能にし、 特にCPUをオンにすることで、 特定のメモリを削減し、 ディスクを強制的にディスクを移動させるための設定を制限する 、 メモリを制限する メモリを制限する と メモリを解除する 、 メモリを制限する メモリを制限する 設定 設定 メモリを制限する 設定 メモリを 設定 設定 設定 メモリを し、 メモリを メモリを メモリを メモリを 制限する メモリを メモリを 制限する 制限する 制限する メモリを メモリを 制限する メモリを 設定 メモリを メモリを 制限する メモリを メモリを メモリを メモリを メモリを メモリを 制限する モード メモリを 制限 モード メモリを 制限する する 制限する メモリ メモリを メモリを メモリを メモリを メモリを 制限する メモリを メモリを メモリを メモリを メモリを メモリ 制限する 制限する 制限する 制限する 制限する 制限する 制限する メモリを メモリを

### 5.6 ユーザレベルで複数の独立したアプリケーションを拡張 {#56-extending-multiple-independent-applications-at-the-user-level}

RK chips_connect のユーザレベルのアプリケーション基盤は、タスクに基づいています。タスクは、各 RC ユーザメッセージが独立したため、RC タスクは複数のプロセス開発 EP ユーザー メッセージを管理します。EP タスクは、複数のプロセスのマルチスレッドをサポートしていません。タスク ID は、最初のコンペ、最初のサービスベースに割り当てられ、特定の ID を指定することはできません。デフォルトの参照ケース アプリケーションは、タスクや他のリソースに縛られていないので、タスク タスク ID には実装できません。 並列で複数の独立したアプリケーション。 アプリケーション ID とタスクの所有権を持つユーザーメッセージに基づいて複数の独立したアプリケーションを拡張することをお勧めします。たとえば、RK RT-Thread chips_connect のマルチアプリケーションソリューション:

1. ユーザーメッセージルールを定義し、アプリ管理を追加します。

```text
struct task_user_cmd_st {
    unsigned int app_id;
    unsigned int cmd;
    unsigned char data[4];
};
```

2. EPアプリケーションは、アプリケーション、ユニークなapp_idを登録します

3. RC は、メッセージ、ユニークな app_id を送信

4. EPメインプログラムでは、app_idに基づいてアプリケーションメッセージコールバックをトリガーします

5. EP アプリケーションは、タスクの申請/リリースを含むメッセージを処理する

![オリジナル技術図、ページ27](/docs/rockchip-pcie-ep-standard-card/assets/en-p027-vector-05.webp)

*オリジナルテクニカルフィギュア、27ページ*

## 6. .. チップは構成を接続します {#6-chips-connect-configuration}

### 6.1 EPカードユーザーレベルのデバイスドライバ {#61-ep-card-user-level-device-driver}

EPカードユーザーレベルデバイスドライバーは、カーネルモジュールやユーザーレベルのAPPなど、RC側で実行するEP関数ドライバを参照します。

#### 6.1.1 利用-RC-DMAモード {#611-using-rc-dma-mode}

EPカードがRK RCデバイスに接続されたときにのみ、使用-RC-DMAモードが動作し、PCIe帯域幅を最大限に高めることができます。デフォルトでは、EP側DMAのみが利用されます。使用-RC-DMAモードの原則は、RC側のDMAを有効活用することです。 EPがRCにデータを書き込みた場合、EPのDMAに呼び出します。RCがEPにデータを書き込みた場合、干渉することなくRCのDMAに呼び出します。 RC側DMAは、メモリインバウンドマッピングをした物理的なスペースにデータを転送する制限があります。 そのため、BAR2はRC DMAの使用のために割り当てられます。 デフォルトサイズは、EP- 側 dts 設定で変更できる 64M です。このメモリは、特に send_buff_size が設定されているときの初期化フェーズ中に、RC が EP にデータを書き込むときにのみ使用されます。また、send_buff_size よりも小さくする必要はありません。モードを有効化しないと、RC および EP デバイスドライバが変更されます。上層アプリケーションの初期化フェーズのパラメータ構成のみが必要です。

```text
dev_attr.using_rc_dma = 1; //使⽤RC DMA
dev_attr.rc_dma_chn = 1; //通道1，⽀持0/1
```

有効化後、RCアプリケーションで次のLOGを観察することができます。

```text
rk pcie version: v2.0.0 - 202300927
using rc dma: 1, chn: 1   //使能RC DMA，通道1
open rkrmd: /dev/pcie-rkep-0000:01:00.0 Success.
```

EP アプリケーションがタスクを作成すると、次の LOG が表示されます。

```text
task create id: 1
using rc dma: 1
```

推奨構成シングルEPシナリオ:using_rc_dmaを有効にし、チャンネル0に構成することをお勧めします。 複数のEPシナリオ:EPの独自のDMAを使用して、各EPのほぼ同じ伝送速度を維持できるデータを転送するために、using_rc_dmaを無効にすることをお勧めします。

## 7. . チップの典型的なビジネスシナリオは接続します {#7-typical-business-scenarios-of-chips-connect}

### 7.1 EPのビデオ加速カード {#71-ep-video-acceleration-card}

ビデオアクセラレーションカードは、PCIEバスでRCのビデオストリームをEPに転送し、デコードと処理のために、PCIEバスを介してディスプレイ用のメインチップに戻します。 基本データフロー処理は、以下の図に示します。

![オリジナル技術図29ページ](/assets/localized/figures/en/278cd2d99a70ed3a32c6.webp)

*オリジナルテクニカルフィギュア29ページ*

ストリーム送信者は、最初にビデオストリームからストリームデータを取得し、準備された送信ストリームバッファにコピーし、PCIE DMAを介してPCIEの反対側の端にあるrecvストリームバッファにストリームデータを送信します。 逆の端は、VDEC から VPSS までの流れを抽出し、データを 2 つのストリームを出力します。 合成用GPUに1つのストリームが送られ、処理用にRKNNに他のストリームが送られます。 合成データは、準備された送信ストリームバッファにコピーされ、PCIE DMAの反対側のPCIEの逆の端にあるrecvストリームバッファにデータが送信されます。 反対の端はデータを抽出し、表示のためのVOモジュールにそれを送信します。 SDK は、送信者と受信者の両方のストリームバッファを実装しており、初期化フェーズ中にパラメータを設定することで使用できます。 ユーザーは、ビジネスプロセスに集中する必要があります。

## 8. . チップは受諾の基準を接続します {#8-chips-connect-acceptance-criteria}

下記の手順に従って、カスタム機能の開発を開始する前に、PCIe EP開発キットを使用するときに、ソフトウェア、ハードウェア、および基本的なビジネスプロセスが正しく機能していることを確認することをお勧めします。

### 8.1 開発パッケージリスト {#81-development-package-list}

ディレクトリ構造の紹介

```text
.
├── bootloader                    # pcie ep bootloader源码⼯程
├── build                         # build编译脚本
├── core
│   ├── api                       # sdk对外api，包含rc和ep
│   └── component                 # pcie组件，主要是负责buf管理，消息通知等
│   └── framework                 # 框架层，主要负责和OS交互，对上提供系统能⼒以及PCIE功能
├── docs                          # PCIE EP SDK⽂档介绍
├── examples
│   ├── pcie_camera_test          # EP卡典型业务，抓取EP Camera数据数据处理，仅android端使⽤
│   ├── pcie_speed_test           # EP卡典型业务，PCIE传输速率测试Demo
│   └── pcie_video_test           # EP卡典型业务，视频卡Demo
│   └── pcie_download_test        # EP卡RC下载固件启动⽅案Demo
│   └── pcie_auto_test            # EP卡功能⾃动化测试Demo
│   └── windows                   # EP卡Windows测试Demo
└── images                        # 功能验证固件
└── patch*                        # 补丁⽬录
└── third-party                   # 第三⽅依赖
```



開発パッケージのメインディレクトリの紹介:コア/フレームワークディレクトリは、メモリ割り当て管理、ロギング機能、linked_list、DMA、PCIe CONFIG、およびその他のRCおよびEP共通コンポーネントを含む基本的な機能を実装しています。フレームワーク/コア/pcie:チップDMA構成と相互作用する責任のあるDMA転送を実装します。フレームワーク/コア/メモ:異なる構成の下でメモリ割り当てとリリースを実行します。フレームワーク/オースアル:フレームワーク/オース: OS インターフェイスの実装をカプセル化し、上位層から異なる OS の違いをシールドします。フレームワーク/ベース:リンクリスト、キューなど、基本的なデータ構造を実装します。 core/component ディレクトリは、RC および EP インターフェイスの実装をカプセル化し、buf 管理、メッセージ通知、データ転送などを実行し、OS を呼び出しずに開発するための特定の API を外部に提供します。このディレクトリは、ep_pcie: buf 管理、メッセージ通知、および PCIe EP パートの関連実装を担当する 3 つの部分で構成されます。 rc_pcie: バグ管理、メッセージ通知、およびPCIe RCの部分のためのデータ転送関連の実装を担当する。 cc_pcie_type.hとcc_cmp_pcie_type.h:RCとEP間の外部通信のための統一されたデータ構造とデータ型を提供します。 core/apiディレクトリは、異なるシステムユーザーインターフェイスレイヤーの実装をカプセル化し、ユーザー開発のための特定のAPIを提供します。 このディレクトリは4つの部分で構成されます。: RK EPは、アーム環境をサポートするだけを必要とします。そのため、この部分は、追加のロジックを実行せずにコンポーネント/ ep_pcieインターフェイスをカプセル化します。 rc /ウィンドウ: Windowsシステムは、ドライバフォームを使用して開発され、ユーザーのためのioctl呼び出しを提供します。 rc /その他:Windows以外の他のシステムでは、ドライバ開発を使用する必要はありません。そのため、この部分はドライバーの生成のみがカプセル化されます 追加のロジックを実装せずにコンポーネント/rc_pcie インターフェイス。

build: ディレクトリは、Linux、Android、およびWindowsをサポートするSDKのコンパイルと構造を実装しています。 docs: 標準EPボードのドキュメント。 例:異なるテストサンプル、サンプル導入、および操作手順を提供します。 対応するディレクトリのREADMEを参照してください。 画像: ディレクトリには、基本的な機能テストのために直接使用できるファームウェアとサンプルが含まれています。 patch*: SDKパッケージに対応するパッチ、LinuxおよびAndroidシステムをサポートしています。 パッチの指示は、パッチ*/READMEで見つけることができます。

### 8.2 パッチ更新 「パッケージを更新」ソースコードのワンクリック効果 {#82-patch-update-one-click-effectiveness-for-update-package-source-code}

Objective 標準カードドライバーバージョンのアップグレードをテストし、「Update Package」ディレクトリにパッチをワンクリックで追加できます。 方法をテストして下さい RK3588:

```text
./ep_patch.sh release patch-kernel5.10/更新包 ./path-to-dst/
```

RK3568:

```text
./ep_patch.sh release patch-kernel4.19/更新包 ./path-to-dst/
```

追加ノート:パッチパッケージの生成:

```text
./ep_patch.sh release ./.. patch-kernel5.10/更新包
cd ./../kernel/
git checkout develop-4.19
cd -
./ep_patch.sh kernel ./.. patch-kernel4.19/更新包
```

### 8.3 機能的キーログ情報 {#83-functional-key-log-information}

#### 8.3.1 RCサイドのキーレスプシ情報 {#831-key-lspci-information-on-rc-side}

下記の情報を確認してください。バーが有効で、正しく割り当てられます。

MSI は LnkCap, Gen3x4 サポートを適切に割り当て、ASPM は LnkSta, Gen3x4 ステータスカーネルのドライバーをサポートしていません。pcie-rkep Log の例:

```text
01:00.0 Class 1200: Device 1d87:356a (rev 01)
        Control: I/O- Mem+ BusMaster+ SpecCycle- MemWINV- VGASnoop- ParErr- Stepping- SERR-
FastB2B- DisINTx+
        Status: Cap+ 66MHz- UDF- FastB2B- ParErr- DEVSEL=fast >TAbort- <TAbort- <MAbort-
>SERR- <PERR- INTx-
        Latency: 0
        Interrupt: pin A routed to IRQ 157
        Region 0: Memory at f0400000 (32-bit, non-prefetchable) [size=4M]
        Region 2: Memory at 900000000 (64-bit, prefetchable) [size=64M]
        Region 4: Memory at f0200000 (32-bit, non-prefetchable) [size=1M]
        Capabilities: [40] Power Management version 3
                Flags: PMEClk- DSI- D1+ D2+ AuxCurrent=375mA PME(D0+,D1+,D2-,D3hot+,D3cold-)
                Status: D0 NoSoftRst+ PME-Enable- DSel=0 DScale=0 PME-
        Capabilities: [50] MSI: Enable+ Count=4/32 Maskable+ 64bit+
                Address: 00000000fe670040  Data: 0000
                Masking: fffffff0  Pending: 00000000
        Capabilities: [70] Express (v2) Endpoint, MSI 08
                DevCap: MaxPayload 256 bytes, PhantFunc 0, Latency L0s unlimited, L1
unlimited
                        ExtTag+ AttnBtn- AttnInd- PwrInd- RBE+ FLReset- SlotPowerLimit
0.000W
                DevCtl: Report errors: Correctable- Non-Fatal- Fatal- Unsupported-
                        RlxdOrd+ ExtTag+ PhantFunc- AuxPwr- NoSnoop-
                        MaxPayload 256 bytes, MaxReadReq 256 bytes
                DevSta: CorrErr- UncorrErr- FatalErr- UnsuppReq- AuxPwr- TransPend-
                LnkCap: Port #0, Speed 8GT/s, Width x4, ASPM not supported, Exit Latency L0s
<4us, L1 <16us
                        ClockPM- Surprise- LLActRep- BwNot- ASPMOptComp+
```

```text
                LnkCtl: ASPM Disabled; RCB 64 bytes Disabled- CommClk-
                        ExtSynch- ClockPM- AutWidDis- BWInt- AutBWInt-
                LnkSta: Speed 8GT/s, Width x4, TrErr- Train- SlotClk+ DLActive- BWMgmt-
ABWMgmt-
                DevCap2: Completion Timeout: Not Supported, TimeoutDis+, LTR+, OBFF Via
message/WAKE#
                DevCtl2: Completion Timeout: 50us to 50ms, TimeoutDis-, LTR+, OBFF Disabled
                LnkCtl2: Target Link Speed: 8GT/s, EnterCompliance- SpeedDis-
                         Transmit Margin: Normal Operating Range, EnterModifiedCompliance-
ComplianceSOS-
                         Compliance De-emphasis: -6dB
                LnkSta2: Current De-emphasis Level: -6dB, EqualizationComplete+,
EqualizationPhase1+
                         EqualizationPhase2+, EqualizationPhase3+, LinkEqualizationRequest-
        Capabilities: [b0] MSI-X: Enable- Count=128 Masked-
                Vector table: BAR=4 offset=00020000
                PBA: BAR=4 offset=00028000
        Capabilities: [100 v2] Advanced Error Reporting
                UESta:  DLP- SDES- TLP- FCP- CmpltTO- CmpltAbrt- UnxCmplt- RxOF- MalfTLP-
ECRC- UnsupReq- ACSViol-
                UEMsk:  DLP- SDES- TLP- FCP- CmpltTO- CmpltAbrt- UnxCmplt- RxOF- MalfTLP-
ECRC- UnsupReq- ACSViol-
                UESvrt: DLP+ SDES+ TLP- FCP+ CmpltTO- CmpltAbrt- UnxCmplt- RxOF+ MalfTLP+
ECRC- UnsupReq- ACSViol-
                CESta:  RxErr- BadTLP- BadDLLP- Rollover- Timeout- NonFatalErr-
                CEMsk:  RxErr- BadTLP- BadDLLP- Rollover- Timeout- NonFatalErr+
                AERCap: First Error Pointer: 00, GenCap+ CGenEn- ChkCap+ ChkEn-
        Capabilities: [148 v1] #19
        Capabilities: [168 v1] Address Translation Service (ATS)
                ATSCap: Invalidate Queue Depth: 00
                ATSCtl: Enable-, Smallest Translation Unit: 00
        Capabilities: [178 v1] Page Request Interface (PRI)
                PRICtl: Enable- Reset-
                PRISta: RF- UPRGI- Stopped+
                Page Request Capacity: 00000001, Page Request Allocation: 00000000
        Capabilities: [188 v1] Latency Tolerance Reporting
                Max snoop latency: 0ns
                Max no snoop latency: 0ns
        Capabilities: [190 v1] L1 PM Substates
                L1SubCap: PCI-PM_L1.2+ PCI-PM_L1.1+ ASPM_L1.2+ ASPM_L1.1+ L1_PM_Substates+
                          PortCommonModeRestoreTime=10us PortTPowerOnTime=10us
        Capabilities: [1a0 v1] #16
        Capabilities: [1d0 v1] Vendor Specific Information: ID=0002 Rev=4 Len=100 <?>
        Capabilities: [2d0 v1] Vendor Specific Information: ID=0006 Rev=0 Len=018 <?>
        Capabilities: [2e8 v1] #15
        Kernel driver in use: pcie-rkep
```

#### 8.3.2 EP-side spl.binのブートの丸太 {#832-ep-side-splbin-boot-log}

次の情報を確認します。カーネルフェーズは「すでにリンク」ログの例を印刷します。

```text
... #spl关键打印

U-Boot SPL board init
RKEP: Init PCIe EP
RKEP: 188259 - PHY Mode 0x4
RKEP: 189537 - RKEP: GRF:904=7, a04=7...
RKEP: 190138 - RKEP: GRF:904=7, a04=f...
RKEP: 190487 - RKEP: GRF:904=f, a04=f...
RKEP: 190827 - RefClock in common clock_mode
RKEP: 200593 - BAR0: 0x3c000000
RKEP: 200864 - BAR2: 0x010000000
RKEP: 201247 - init PCIe fast Link up
RKEP: 218243 - Link up 230011
RKEP: 259699 - Done

... #内核关键打印

[00-06-34.831][    3.148198] rk-pcie-ep fe150000.pcie: bar0: assigned [0x3c000000-3c3fffff]
[00-06-34.834][    3.149015] rk-pcie-ep fe150000.pcie: bar2: assigned [0x40000000-43ffffff]
[00-06-34.834][    3.149027] rk-pcie-ep fe150000.pcie: no vpcie3v3 regulator found
[00-06-34.837][    3.149046] rk-pcie-ep fe150000.pcie: already linkup
[00-06-34.837][    3.149320] rk-pcie-ep fe150000.pcie: register misc device pcie_ep
```



#### 8.3.3 EP エンド PCIe.bin ブートの丸太 {#833-ep-end-pciebin-boot-log}

下記の情報を確認してください。 pcie.binの実行時間を記録します

| バージョン | 期間 |
| --- | --- |
| V1.00 | 360ms |

SPL フェーズは「すでにリンクアップ」カーネルのフェーズプリント "already linkup" ログ例をプリントします。

```text
#pcie.bin关键打印
PCIe_EP Release Time: Jan  2 2025 V2.20
Gen3x4
```

```text
phyMode4
HW
controlelr initialed
GRF:904=0007, a04=0007...
GRF:904=004F, a04=004F...
phy locked
phy initialed
vid=0x1D87 did=0x356A
ms=000C
Linking, ltssm:
00000001
00000002
00000007
00210022
00210023
00230011
Link up
rst_fun1
Link stable, ltssm
00230011
out

... #spl关键打印

U-Boot SPL board init
RKEP: Init PCIe EP
RKEP: already link up

... #内核关键打印

[00-06-34.831][    3.148198] rk-pcie-ep fe150000.pcie: bar0: assigned [0x3c000000-3c3fffff]
[00-06-34.834][    3.149015] rk-pcie-ep fe150000.pcie: bar2: assigned [0x40000000-43ffffff]
[00-06-34.834][    3.149027] rk-pcie-ep fe150000.pcie: no vpcie3v3 regulator found
[00-06-34.837][    3.149046] rk-pcie-ep fe150000.pcie: already linkup
[00-06-34.837][    3.149320] rk-pcie-ep fe150000.pcie: register misc device pcie_ep
```

### 8.4 機能的ファームウェアの焼却 {#84-functionality-firmware-burning}

クイックスタートを必要とする製品フォームであるかどうかを確認し、「単一EPカードインターフェースユニバーサルRC」セクションを参照してください。 主に、関連するPCアップグレード燃焼検証を実行して、ストレージソリューションが使用されるかを確認し、対応するPCのアップグレードを確認します。 ストレージデュアルストレージEPブート 詳細情報については、「EPカードファームウェアコンパイル」セクションを参照してください。

### 8.5 性能 ユーザースペース テストのデモ - PCIe の速度テスト {#85-performance-user-space-test-demo---pcie-speed-test}

#### 8.5.1 目的のテスト {#851-testing-objectives}

主に、事業基本を確認します。: 線付き DMA から RC 側への EP 転送、 DMA 転送速度、双方向 DMA 転送ローカル DMA を RC 側、 DMA 転送速度、双方向 DMA 転送 BAR マッピング、通常アクセス ELBI が動作し、EP MSI への中断イベント通知をトリガーする RC をサポート、EP が実行するイベント通知を RC にトリガーするサポート、要件に基づいて、検証: DMA のサポートが RK が RC に転送される場合、RC は、ローカル EP への転送をサポートし、DMA は、RC を EP に転送します。

#### 8.5.2 試験方法 {#852-testing-method}

詳細は、ドキュメント例/pcie_speed_test/README.md をご覧ください。

#### 8.5.3 RK3588 Gen3x4テスト結果 {#853-rk3588-gen3x4-test-results}

試験装置RC:RK3588-EVB1-LP4X-V10 PCIe 3.0 2.4Gの主中心および1.8Gの補助の中心が付いている4車車線、 CPU/Dramは高周波EPに置きました:RK3588-EVB4-LP4X-V10 PCIe 3.0 2.4Gの主要な中心が付いている4車線および1.8Gの補助中心、CPU/Dramは高周波標準EP版Rockchip_PCIE_EP_Standard_Card_20231215.tar.gzテスト 変数に置きました:EP DMAエンジンtask_num = 1テスト

| DMAのサイズ | 64B | 256B | 4K | 64KB | 1MB | 4MB |
| --- | --- | --- | --- | --- | --- | --- |
| RC 読み込み (DMA 書き込み) | 0.16MB/S | 0.65MB/S | 10.4MB/S | 165.8MB/S | 1898.7MB/S | 3271.3MB/s |
| RC書き込み(DMA読み取り) | 0.17MB/S | 0.73MB/S | 11.0MB/S | 171.1MB/S | 1630.6MB/S | 1735.6MB/s |

説明: テストがRCによって開始され、デフォルトのEP DMAエンジンを使用する場合は、書き込みテストは効果的にEP DMA読み取りであり、読み取りテストは効果的にEP DMA書き込みです。 テストの粒度が小さくなると、よりスケジューリングが関与し、パフォーマンスが低下するが、全体的なパフォーマンスはマルチスレッドを使用して改善することができます。

#### 8.5.4 RK3588 Gen2x1テスト結果 {#854-rk3588-gen2x1-test-results}

試験装置RC: RK3588-EVB1-LP4X -V10 PCIe 3.0 4レーン 2.4G コアと 1.8G の小型コア。 EP: RK3588-EVB4-LP4X -V10 PCIe 3.0 4レーン(Gen2 1レーンへ)、2.4G は、コアコアと1.8G を小型コアにしました。 標準EP版 Rockchip_PCIE_EP_Standard_Card_20231215 .tar.gz テスト変数:

EP DMAエンジンtask_num = 1テスト結果を利用する

| DMAのサイズ | 64B | 256B | 4K | 64KB | 1MB | 4MB |
| --- | --- | --- | --- | --- | --- | --- |
| 書く | 0.16MB/S | 0.64MB/S | 10.2MB/S | 147.6MB/S | 394.0MB/S | 396.2MB/s |
| 読む | 0.17MB/S | 0.70MB/S | 11.0MB/S | 149.2MB/S | 384.0MB/S | 384.1MB/s |

説明: 試験がRCによって開始され、デフォルトのEP DMAエンジンを使用する場合は、書き込みテストは実際にEP DMA読み取りに対応し、読み取りテストは実際にEP DMA書き込みに相当します。テストの粒度が小さくなると、よりスケジューリングが関与し、パフォーマンスが低下するが、全体的なパフォーマンスはマルチスレッドを利用することによって改善することができます。

#### 8.5.5 RK1820 Gen2x1テスト結果 {#855-rk1820-gen2x1-test-results}

試験装置RC:RK3588-EVB1-LP4X-V10 PCIe 3.0 4車線、大きい中心2.4Gの少し中心1.8G EP:RK1820 PCIe 2.0 1車線標準的なEP版RC - Rockchip_PCIE_EP_Standard_Card_20250523_V3.1.0.tar.gz EP - RK RT-Thread SDKはv5.1.x枝テスト 変数を開発します:EPを使用して下さい:EP DMAエンジンtask_num = 1 RK1820 DRAMの記憶テスト結果

| DMAのサイズ | 64B | 256B | 4K | 8K | 64KB | 512KB |
| --- | --- | --- | --- | --- | --- | --- |
| RC書き込み(EP DMA Read) | 3MB/S | 10MB/S | 136MB/S | 188MB/s | 303MB/s | 317MB/s |
| RC 読み取り (EP DMA 書き込み) | 3MB/S | 11MB/S | 143MB/S | 237MB/S | 363MB/s | 382MB/s |

説明: テストが RC によって開始され、デフォルトの EP DMA エンジンを使用する場合は、書き込みテストは実際に EP DMA 読み取りであり、読み取りテストは実際に EP DMA 書き込みです。 より小さいほど、テスト粒度が小さくなり、スケジューリングが伴います。性能が悪化しますが、複数のスレッドを開くことで全体的なパフォーマンスが向上します。 EP Linux OS と比較して、RT-Thread OS はリアルタイムシステムで、ユーザーレベルのプログラムを迅速に実行できます。

割込みに対応するため、小粒度データ転送は高スループットを維持しています。

### 8.6 パフォーマンス ユーザースペーステストデモ - PCIe Loopback Test {#86-performance-user-space-test-demo---pcie-loopback-test}

#### 8.6.1 目的をテストして下さい {#861-test-objective}

典型的なパケットの送信と受信シナリオをカウントし、シリアルプロセスの応答時間の長さを測定します。

![元の技術的な図、ページ 38](/docs/rockchip-pcie-ep-standard-card/assets/en-p038-vector-06.webp)

※オリジナル技術図、38ページ*

#### 8.6.2 試験方法 {#862-testing-method}

詳細は、例/pcie_speed_test/README.md のドキュメントを参照してください。

#### 8.6.3 RK3588 Gen2x1テスト結果 {#863-rk3588-gen2x1-test-results}

試験装置RC:RK3588-EVB1-LP4X-V10 PCIe 3.0 2.4Gの主中心および1.8Gの二次中心が付いている4車線

EP:RK3588-EVB4-LP4X-V10 PCIe 3.0 4車線(Gen2 1車線に引き起こされる) 2.4Gおよび1.8G標準EP版Rockchip_PCIE_EP_Standard_Card_20231215.tar.gzテスト変数の二次中心との。EP DMAエンジンtask_numを利用する= 1テスト結果

| DMAのサイズ | 4K |
| --- | --- |
| 最少/最高 | 105us/724us |

説明: テストがRCによって開始され、デフォルトのEP DMAエンジンが使用されている場合、書き込みテストは効果的にEP DMA読み取りであり、読み取りテストはEP DMA書き込みを効果的に行います。テスト結果は、初期化プロセスの偏差の影響を排除し、テストの1秒後に統計値です。テスト結果は、連続パケット伝送下にある最良のケースシナリオを表します。最悪のケースシナリオを構築するために必要な間隔とその他の負荷を調整します。

#### 8.6.4 RK1820 Gen2x1テスト結果 {#864-rk1820-gen2x1-test-results}

試験装置RC:RK3588-EVB1-LP4X-V10 PCIe 3.0 2.4Gおよび1.8G EPの二次中心の4車車線:RK1820 PCIe 2.0 1車線標準的なEP版RC - Rockchip_PCIE_EP_Standard_Card_20250523_V3.1.0.tar.gz EP - RK RT-Thread SDKはv5.1xブランチ テスト変数を開発します:: EP DMAエンジンtask_num = 1 RK1820 DRAMの記憶試験結果を利用する

| DMAのサイズ | 4K |
| --- | --- |
| 最少/最高 | 83us/139us |

注:

試験がRCによって開始され、デフォルトのEP DMAエンジンを使用するならば、書き込みテストは実際にEP DMAの読み取りに対応し、読み取りテストはEP DMA書き込みに対応しています。テスト結果は、最初のバイアスの影響を除外するテストの1秒後に統計値です。テスト結果は、連続パケット伝送下にある最高のケースシナリオを表しています。最悪のケースシナリオを構築するための要件に応じてギャップやその他の負荷を調整してください。

### 8.7 互換性の列挙 {#87-compatibility-enumeration}

目的をテストして下さい EP板検出の両立性そして堅牢性を検証して下さい、同一証明し、異なるRCsの列挙。 試験方法 RK EPは主にRCsとインターフェイスします:

| EP装置 | RC装置 | コールドブート | サスペンドからウェイク | ホットブート | 確認方法 |
| --- | --- | --- | --- | --- | --- |
| RK3588 EVB4 V11 | RK3588 EVB1 V10 | 20/20 | 20/20 | 20/20 | Linux: lspci \| grep 356a _ ソート済み |
| RK3588 EVB4 V11 | PC ubuntuの | 20/20 | 20/20 | 20/20 | Linux: lspci \| grep 356a _ ソート済み |
| RK3588 EVB4 V11 | PCの窓 | 20/20 | 20/20 | 20/20 | デバイスマネージャが対応するデバイスを確認 |
| RK3568 iotest 装置 | RK3588 EVB1 V10 | 20/20 | 20/20 | 20/20 | Linux: lspci \| grep 356a _ ソート済み |
| RK3568 iotest 装置 | PC ubuntuの | 20/20 | 20/20 | 20/20 | Linux: lspci \| grep 356a _ ソート済み |

注意:実際の製品は、できるだけ多くのターゲットRCデバイスをカバーする必要があります。 コールドブート:PC電源オフ、電源オン、電源オン、電源ボタンを押します。 Suspendからウェイク:RK RC:入退出し、POWERボタンで中断します。 Ubuntu:デスクトップバージョンは、インターフェイスボタン、確認される他のシナリオを介して入力することができます。 Windows:CTRL + Lキーの組み合わせが入力され、他のシナリオが確認されます。 ホットブート:RK3588:ルート特権を入力し、ルートの特典を入力して、シェルの再起動コマンドをシェルに入力します。

Ubuntu: ルート権限を入力し、シェルインターフェイスで再起動コマンドを入力します。 Windows:デスクトップでは、ALT + F4キーの組み合わせでリセットオプションをポップアップし、リセットを選択、一部のPCは直接電源ボタンリセットをサポートしています。

### 8.8 互換性EPの調整およびRCの再列の検出 {#88-compatibility-ep-reset-and-rc-re-enumeration-detection}

目的テスト オブジェクトテストは、次の側面に焦点を当てて、「EPスタンドアローンリセット」のシナリオの下でビジネスの堅牢性をテストします。 PCIeは、通信が正常に回復しているかどうか、ビジネスが繁栄しているかどうかにかかわらず、PCIeは、上記の機能テストがすべての正常であることを条件下で実施し、例/ pcie_auto_testの実行ファイルをコンパイルする必要があります。 試験環境をデプロイする例/pcie_auto_test/README.md のドキュメントを参照して下さい。 PCIe は、/rescan の機能を実行します。./pcie_auto_test_rc 2 0 と ./pcie_auto_test_rc 3 0 RC 側の 0 番目のデバイスを選択するために削除し、Rescan 操作. 通信が正常に復元されるかどうか、ビジネスが実行されるかどうか ./pcie_auto_test_rc 0 0 0 RC側で、API の安定性操作のための 0 番目のデバイスを選択します。

### 8.9 機能OTA {#89-functional-ota}

クイックスタートアップを必要とする製品形態である「単一EPカードユニバーサルRC」セクションを参照し、主に対応するOTA検証を実行して確認してください。 シングルストレージデュアルストレージEPブート 詳細参照については、「EPカードOTA」セクションを参照してください。

## 9. . チップは例外処理を接続します {#9-chips-connect-exception-handling}

### 9.1 RC側x86プラットフォーム PCIeレポートmmapの初期化、操作許可されていない {#91-rc-side-x86-platform-initialization-of-pcie-reports-mmap-failed-operation-not-permitted}

```text
root@rk:/home/rc-sample# ./pcie_test 10240
resource path = /sys/bus/pci/devices/0000:01:00.0/enable
resource path = /sys/bus/pci/devices/0000:01:00.0/resource0
mmap failed, ret = 0, Operation not permitted
ep dev num : 1
Segmentation fault (core dumped)
```

回答: この問題は、Ubuntuのリリースで、バージョン20.04から始まり、Linuxカーネルロックダウン機能を導入しました。セキュアブートがBIOSで有効になっている場合、カーネルロックダウンをアクティブにし、mmapの故障につながる。これを解決するには、BIOSを入力し、通常続行するためにセキュアブートを無効にする必要があります。

### 9.2 巨大なページ構成 {#92-hugepage-configuration}

RKプラットフォームは、実際のシステムに基づいて、他のプラットフォームのサポートサイズがサポートしている間、2M、32M、1GBの巨大なページサイズをサポートしています。単一のH巨大ページのサイズの構成は、単一の送信バッファのサイズよりも大きくなっていて、SDK内のシングル受信バッファが1つである必要があります。そして、巨大なページ数は、必要なバッファの量を超える必要があります。例えば、5つのBuffを4Mに送り、各Buffが4Mで5つはBuffを受け取ります。各Buffが8Mの場合、Buffが最大32Mの場合は、この設定は必須ではありません。 バッファ = (int) (5 / (32M / 4M)) を送るために必要な巨大なページの数 + 1 = 1 バッファ = (int) を受け取るために必要な巨大なページの数(5 / (32M / 8M) + 1 = 2 最終構成は、default_hugepagesz=32M、巨大ページ=32M、巨大ページ=3

#### 9.2.1 X86プラットフォーム {#921-x86-platform}

巨大なサイズのサイズをチェック

```text
rk@debian:~$ cat /proc/meminfo | grep Huge
HugePages_Total:       2
HugePages_Free:        2
HugePages_Rsvd:        0
HugePages_Surp:        0
Hugepagesize:    2048 kB
Hugetlb:         4096 kB
```

サイズを 1GB に変更

cmdline パラメータを変更し、 /etc/default/grub を編集し、default_hugepagesz=1G を追加

```text
GRUB_CMDLINE_LINUX_DEFAULT="quiet default_hugepagesz=1G hugepagesz=1G hugepages=1"
GRUB_CMDLINE_LINUX=""
```

設定を生成

```text
/usr/sbin/grub-mkconfig -o /boot/grub/grub.cfg
```

デバイス再起動またはシステムカルト電源を再起動 大きさとカウントをチェック, cat /proc/meminfo \| grep 巨大ページサイズ

```text
rk@debian:~$ cat /proc/meminfo | grep Huge
HugePages_Total:       1
HugePages_Free:        1
HugePages_Rsvd:        0
HugePages_Surp:        0
Hugepagesize:    1048576 kB
Hugetlb:         1048576 kB
```

#### 9.2.2 RKプラットフォーム {#922-rk-platform}

カーネルのエンabling 巨大なページ構成

```text
+++ b/arch/arm64/configs/rockchip_linux_defconfig
@@ -1,5 +1,10 @@
 CONFIG_DEFAULT_HOSTNAME="localhost"
 CONFIG_SYSVIPC=y
+CONFIG_HUGETLBFS=y
 CONFIG_NO_HZ=y
 CONFIG_HIGH_RES_TIMERS=y
 CONFIG_PREEMPT_VOLUNTARY=y
```

デフォルトサイズと巨大なページの番号を設定する: プロパティの3つを追加します。 default_hugepagesz = 32M巨大ページ = 32M巨大ページ = 16 cmdline, 設定 巨大なページのサイズで32M、利用可能な番号 16.

```text
+++ b/arch/arm64/boot/dts/rockchip/rk3588-linux.dtsi
@@ -6,7 +6,7 @@

 / {
        chosen: chosen {
-               bootargs = "earlycon=uart8250,mmio32,0xfeb50000 console=ttyFIQ0 irqchip.gicv3_pseudo_nmi=0 clk_gate.always_on=1 pm_domains.always_on=1 root=PARTUUID=614e0000-0000 rw rootwait";
+               bootargs = "earlycon=uart8250,mmio32,0xfeb50000 console=ttyFIQ0 irqchip.gicv3_pseudo_nmi=0 clk_gate.always_on=1 pm_domains.always_on=1 root=PARTUUID=614e0000-0000 rw rootwait default_hugepagesz=32M hugepagesz=32M hugepages=16";
        };

        cspmu: cspmu@fd10c000 {
```

カーネルをコンパイルしてフラッシュします。起動したら、 /proc/meminfo をチェックして、正常に追加されているかどうかを確認します。

```text
[root@RK3588:/userdata]# cat /proc/meminfo | grep Huge
HugePages_Total:      16
HugePages_Free:       16
HugePages_Rsvd:        0
HugePages_Surp:        0
Hugepagesize:      32768 kB
Hugetlb:         1048576 kB
```

### 9.3 カーネルエラーやバスエラーをアカウントでユーザcmdエリアまたはEP情報エリアでAPIインターフェイス経由で操作した後に割り当てる {#93-encountering-kernel-errors-or-bus-errors-after-operating-on-the-user-cmd-area-or-ep-info-area-via-api-interfaces}

この問題につながる可能性がある2つの主な理由があります。

1. 記憶のこのブロックを操作するために、memsetやmemcpyなどのインターフェイスを利用します。

2. アプリケーションのコンパイル最適化レベルは -O1 を超えます。 最初のシナリオでは、コードを見直して、memset や memcpy などのインターフェイスを削除し、代わりに操作用のループに使用します。

2番目のシナリオでは、最適化レベルを削減したり、コンパイルパラメータ -fno-tree-looptimize を追加してループの最適化を無効にすることができます。

### 9.4 Windowsのドライバーのコンパイル環境を造る {#94-building-the-windows-driver-compilation-environment}

現在のドライバーの開発および確認のプラットホーム:システム版Windows 10 2004年、WDK版10.0.19041.685。

1. システムバージョンの確認

コンピュータのプロパティを右クリックしてシステムのバージョンをチェックするか、Win + Rを押し、主にオペレーティングシステムの内部バージョンに焦点を当てて、ウィンバーに入力:19042.1052.

```text
版本                Windows 10 专业版
版本号              20H2
安装⽇期            2021/6/5
操作系统内部版本     19042.1052
```

2. VS2019とWDKをダウンロードしてインストールし、ガイダンスのオンラインチュートリアルを参照してください。

3. Windows ホスト上でのドライバー署名の執行を無効にします。, ここでは、提供される 3 つの方法があります: 高度なスタートアップオプション: コンピュータを再起動し、起動プロセス中に高度な起動オプションを入力します。 (通常、起動時に F8 を押す必要があります). 高度な起動オプションメニューで, あなたが "無効なドライバのシグネチャーの執行" または同様のオプションを参照してください場合, このオプションが選択されます, その後、デジタル署名の検証がオフになります. コマンドプロンプトを使用して (一時的な無効化のみ): オープンコマンドプロンプト (管理者として). 次のコマンドを入力します。: 編集ディスクエディタは、または「インストール」を有効にします。 [システム] 設定] と [システム] 設定] ローカル 設定] 設定] ローカル 設定を有効にします。 [システム] 設定] 設定] ローカル または [[システム] 設定] ローカル 、[システム] 設定] 設定] または [ローカル 設定] 設定] 設定] ローカル ローカル または [ローカル設定] 、[システム] 設定] 設定] 設定] 設定] 設定を [ローカル 、[システム ([ローカル 、[ローカル 、[ローカル 、[ローカル 、[システム] 設定] 、[ [ローカル 、[システム] 、[グループ] 設定] 設定] 設定] 設定] 、[ [ローカル 、[ [ローカル 、[ [ローカル ローカル 設定] ローカル 設定] 、[ [ローカル ローカル ローカル ローカル ローカル 設定] コンピュータを再起動すると、デスクトップの右下隅にある「テストモード」という単語が表示された場合、これはデジタル署名検証が無効になっていることを示します。 デジタル署名が無効にされていない場合、ドライバはインストールできません。

4. ロードプロジェクトコンパイル VS プロジェクトファイルはビルド/ウィンドウ/rk_projectsディレクトリにあります。, 単に開きます rk_projects.sln. プロジェクトrc_pcieは4つの構成(異なった構成を支えるドライバーのプロジェクトですWindows 10 2004版の後で非推奨されるあるAPIが原因で、構成を通して分離を要求します):Debug_eq_win10_2004:Windows 10 2004 Debug_less_win10_2004をより大きいシステムのためのデバッグ環境、より少ないシステムのためのdebugの環境、Windows 10に2004 Release_eq_win10_2004を等しいシステムのための解放の環境、よりよりより大きいシステムのためのWindows 10 2004 Release_less_win10_2004:システムのためのリリースの環境、より少しのためのより小さいシステムのためのより少しのためのシステムのための解放のシステムのためのより少ないシステムのためのより少ないシステムのためのより少ないシステムのための解放の環境、より少ないシステムのためのシステムのためのシステムのためのシステム Windows 10 2004 に等しいか、または同輩のドライバーがきちんと機能しているかどうか確認するために使用される Debug および解放構成を支えるプロジェクトの例はテスト プロジェクトです。 コンパイルが成功すると、ドライバーとテストファイルがビルド/ウィンドウ/rk_projects/x64ディレクトリに出力されます。

### 9.5 Windows アプリケーション実行エラー: MSVCP140.dll と vcruntime140.dll が見つかりません {#95-windows-application-execution-error-msvcp140dll-and-vcruntime140dll-not-found}

Visual Studio 2015 の Visual C++ 再配布可能なダウンロードとインストール

### 9.6 Windowsデバッグモードのデバッグプログラム設定を変更しようとするとエラーが発生します。 値は、セキュアブートポリシーによって保護され、変更または削除することはできません {#96-error-occurs-when-attempting-to-modify-debug-program-settings-in-windows-debugging-mode-the-value-is-protected-by-secure-boot-policy-and-cannot-be-modified-or-deleted}

Windows 10 BIOS を入力し、「セキュアブート」を「無効」に設定することで、セキュアブートを無効にします。

## 日 時 チップはAPI参照を接続します {#10-chips-connect-api-reference}

詳細は、Rockchip_Developer_Guide_PCIE_EP_Standard_Card_APIsのドキュメントをご覧ください。

{% endraw %}
