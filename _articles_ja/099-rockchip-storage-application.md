---
title: Rockchipストレージアプリケーションガイド:フラッシュ、ブートフロー、パーティション、プログラミングとベンダーストレージ
description: Rockchipストレージアプリケーションガイド:フラッシュ、ブートフロー、パーティション、プログラミングおよびベンダーストレージ — RK-SM-YF-017、V2.2.0; BOOTROM、FTL、MTD、GPT。
translation_key: 099-rockchip-storage-application
slug: 099-rockchip-storage-application
lang: ja
date: '2026-10-23'
author: ArmSoM 編集部 · Rockchip 資料に基づく
category: storage
products: []
tags:
- ArmSoM
- Rockchip
- フラッシュ
- NAND
- EMMC
- ベンダーの貯蔵
- RK3588
excerpt: Rockchipストレージアプリケーションガイド:フラッシュ、ブートフロー、パーティション、プログラミングおよびベンダーストレージ — RK-SM-YF-017、V2.2.0; BOOTROM、FTL、MTD、GPT。
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

# Rockchipストレージアプリケーションガイド:フラッシュ、ブートフロー、パーティション、プログラミングとベンダーストレージ

一般的なベースラインは、RK-SM-YF-017中国語V2.2.0の完全技術体で、英語のみの教材で英語ソースから章をチェックアウトしました。 英語版はV2.5.0を記述していますが、そのリビジョン表はV2.2.0で停止します。カバーは、すべての技術的なコンテンツがより新しいものであることを確立しません。 中国語は中国オリジナルの図を使用しています。英語、ロシア語、ドイツ語は英語のオリジナル図を使用します。 完全英語のみの補足図は、全ての言語で明示的に属性づけられます。 ソースは、カーネルバージョンなしで「すべての製品」をリストします。これは、すべてのArmSoMボードのサポートを確立しません。 これはプラットフォーム参照です。実際の SoC、ストレージコントローラー、デバイス、SDK/BSP、BOOTROM、Loader、U-Boot、カーネル、パーティションスキームを確認します。 ArmSoM ハードウェア検証は行いません。 ベンダーテストの説明と価格は、ArmSoM測定ではなく、ソース情報や履歴例、現在の引用符または供給約束です。

> 安全: 消去、プログラミング、efuse/OTP、再配置およびベンダーID書き込みは、データ損失や不可逆な変更を引き起こす可能性があります。 例では、ID 1(SN)を記述します。プロダクションデバイス上で実行しないでください。デバイス IDとファームウェアを最初にバックアップします。このページはコマンドを実行しません。

[ArmSoM Docs](https://docs.armsom.org/)・[RockchipLinuxカーネル](https://github.com/rockchip-linux/kernel)・[EDITORIAL-NOTES](/docs/rockchip-storage-application/EDITORIAL-NOTES.md)

追加のソース参照(パーティション、U-Boot、ベンダーストレージ、生産プログラミング、オープンソースフラッシュとデュアルストレージ、それぞれ):

- `Rockchip_Introduction_Partition`
- `Rockchip-Developer-Guide-UBoot-nextdev-CN`
- `RK Vendor Storage Application Note`
- `Rockchip量产烧录指南_v1.2`
- `Rockchip_Developer_Guide_Linux_Flash_Open_Source_Solution_CN`
- `Rockchip_Developer_Guide_Dual_Storage_CN`

<!-- Chinese baseline PDF p.5 -->

## ソースの違いと治療 {#source-differences-and-treatment}

下の表は、承認された中国V2.2.0ベースラインに従います。 機密値は、英語のものと静かに置き換えられません。

- §2.3:中国は、`5x4 SOP8/8x6 WSON`としてSPI NORパッケージをリストします。英語ページ9は`5x4 SOP8`のみのリストです。 中国のエントリーが完全に保持されます。
- §2.8: 英語ページ 17 は、SLC NAND / Nand V6 ECC を `16 bits per 1KB` と指定します。中国語の表は `16bits ECC` と言いますが、その§3.1 は別々に `16bits/1KB` を述べています。この英語の明確化は、ソーステーブルを書き換えることなくここに保持されます。
- §4.1:中国ページ23は与えます RK2108 SD ブートとして `N` , 対 者 `Y` このページは英語ページ25ページです。 中国語は与えます RK3328 とりあえず RK3399 EMMC/NAND ブートとして `Y/N` , どことして英語が与えます `N/Y` 両方。 RK3399 SPI の NAND はあります `Y*1` 中国語・中国語 `Y` 英語での 中国語の行名は `RK3229` 対応する `RK3228` 英語での これらのソースの競合は、検証が必要です。テーブルは、ボードの起動サポートを認証するものではありません。
- §4.2: 英語ページ26は、RK3568 / RK3566 USB1セルを`3.0 OTG (RK3568 Only)`として追加的に修飾します。中国語ページ25は`3.0 OTG`のみを言います。 適応チェックのための英語制限は、一般的なRK3566機能を妨げるよりもむしろ含まれています。
- §4.3: ソースのブートオーダーテーブルには`EMMC--`が含まれています。これは保留中の剪定です。図はPDFのpaginationで発信します。両方の部分は、接続を赤色または推測することなく保持されます。
- §7.2: 後続`./drivers/rk_nand/`とテーブルパス`drivers/rkand`が競合します。どちらも保存されます。API名`vendor_storage_read`および`rk_vendor_write`、および`% s`および`% x`などのコード文字列も保持されます。例は直接コンパイル可能で、実行する安全なものではありません。
- §6.1.4–6.1.5: どちらのソースも「Androidツール」でLinuxツールを比較します。これはWindowsに変更されていません。 `RB_CHECK_OFF`およびそのフラグの極性のための元の「read-back call」の単語は不明です。その名前から構成値を引き劣らないでください。

## 1. . ナンキング・コンベンション {#1-naming-conventions}

| 名前 | 説明 |
| --- | --- |
| SPI ナンド | 主にSPI上のNAND、SLC NAND |
| SPI ノル | NORオーバーSPI |
| PP のナンド | 並列周辺機器 NAND、SLC\MLC\TLC NAND |
| フラッシュ | SPI NAND、SPI NOR、PP NANDの総称 |
| ナンド | SPI NANDおよびPP NANDを含むNANDデバイスのための総称 |
| 八角SPI DTRノルフラッシュ | 二重データレートサンプリングによるOctal SPI NORフラッシュ |
| OCTAフラッシュ | Octal SPI フラッシュ、Octal SPI NOR および Octal SPI NAND を含む |

<!-- Chinese baseline PDF p.6 -->

## 2. . フラッシュ入門 {#2-introduction-to-flash}

### 2.1 フラッシュストレージタイプ {#21-flash-storage-types}

広い意味では、フラッシュは、NANDフラッシュとNORフラッシュ技術に基づいてすべての非揮発性ストレージを含みます。EMMCやSPIフラッシュは、RKデバイスで一般的に使用されるだけでなく、PCIe SSD、SATA SSD、およびUFSなど、近年より精通しています。 次の導入は、その違いを説明しています。 ストレージデバイスは主に2つの部品で構成されています:ストレージダイとインターフェイスコントローラ、一般的にダイとコントローラーと呼ばれます。

![2.1 フラッシュストレージの種類:元の英語ソース、ページ 7](/docs/rockchip-storage-application/assets/en-p007-figure-01.webp)

*2.1 フラッシュストレージタイプ: 元の英語ソース、ページ 7*

フラッシュは、図のNAND Flash Arrayによって示されているように、最終的にユーザーデータを保存します。 異なる容量のメーカーは、さまざまな業界向けのストレージデバイスを形成するために、さまざまなコントローラと組み合わせてさまざまな容量を生成します。 例えば、EMMCインターフェースでNANDフラッシュダイがEMMCデバイスとなり、SPIインターフェイスのNORフラッシュダイはSPIフラッシュデバイスとなります。 RKチップと同様に、これらのストレージデバイスは一般的に内部ファームウェアを実行します。 ストレージデバイス実装は以下のとおりです。

<!-- Chinese baseline PDF p.7 -->

| デバイス | デバイス構成 | ホストコントローラ | 特別なホスト・サイド ソフトウェア |
| --- | --- | --- | --- |
| SPI ノル | NOR + SPI インターフェイス | FSPI/SPI コントローラー | 比較的単純:ウェアのレベリングとアウトオブプレースアップデートを備えたファイルシステムが十分 |
| PP のナンド | NAND + 並列インターフェース | NandC のコントローラー | FTL アルゴリズムまたは FTL のファイルシステム |
| SPI ナンド | NAND + SPI インターフェイス | FSPI/SPI コントローラー | FTL アルゴリズムまたは FTL のファイルシステム |
| eMMC | NAND + EMMCインターフェイス+ FTLアルゴリズム | SDMMC/SDHCI のコントローラー | MMCプロトコルフレームワーク |
| SDカード | NAND + SDIOインターフェイス+ FTLアルゴリズム | SDMMCのコントローラー | MMCプロトコルフレームワーク |
| サーターSSD | NAND + SATAインターフェイス+ FTLアルゴリズム | サータコントローラ | SATAプロトコルフレームワーク |
| NVMe SSDの特長 | NAND + PCIe インターフェイス + FTL アルゴリズム | PCIe のコントローラー | NVMeプロトコルフレームワーク |
| UFS | NAND + UFS インターフェイス + FTL アルゴリズム | UFS コントローラー | UFSプロトコルフレームワーク |
| ... |  |  |  |

注:

- フラッシュデバイスは、より高速なインターフェースコントローラー、より大きな内部並列性、大容量化に進化します。
- 上記共通ストレージタイプ以外にも、表面実装パッケージのSD NANDにも対応しています。
- NANDフラッシュに基づく全てのデバイスは、NANDを管理するためのFTLアルゴリズムが必要です。NANDの基本原則について説明しています。
- PP NANDとSPI NANDは独自のFTLアルゴリズムを組み入れないので、ホストソフトウェアはFTLアルゴリズムやファイルシステムを提供しなければなりません。

金型メーカー、ストレージブランド、RKコントローラ間の関係について説明しています。

![2.1 フラッシュストレージの種類:元の英語ソース、ページ9](/assets/localized/figures/en/12081e517cbda9f2f76f.webp)

*2.1 フラッシュストレージタイプ: 元の英語ソース、ページ9*

> 英語ソースの追加(ページ9): FTL、NandC SoC領域コストとPP NANDピンカウント上のMLC / TLC NANDの依存性は、PP NANDインタフェースを段階的にするためにRKを主導しました。 ソースは、SPIフラッシュとして、現在のフラッシュ製品についてその結果を説明します。 これは、ソースプラットフォームの背景であり、すべての現在のArmSoM製品に関する主張ではありません。

<!-- Chinese baseline PDF p.8 -->

### 2.2 フラッシュの選択 {#22-selecting-flash}

SLC NAND、SPI NAND、SPI NOR: GigaDevice 選択リファレンスを使用して、フラッシュコンポーネントの範囲を理解します。 GD コンポーネントの選択参照リンクを参照してください。

### 2.3 フラッシュタイプの短い比較 {#23-brief-comparison-of-flash-types}

複数のRKプライマリストレージタイプの簡単な比較:

| ストレージタイプ | 安定性 | 単位価格 | 共通の次元およびパッケージ | I/O率 | 共通の容量 |
| --- | --- | --- | --- | --- | --- |
| EMMC | おすすめ | グレード | 13x11.5 153 FBGAの | 200M DDR (HS400) | >= 1GB |
| SLC のナンド | ノルナル | ノルナル | 20x12 TSOP48 | 30M の SDR | 128MB~512MB |
| SPI ナンド | ノルナル | 低いです | 8x6 の WSON | 133M SDR 80M DDRの特長 | 64MB~512MB |
| SPI ノル | おすすめ | 低いです | 5x4 SOP8/8x6 WSONの特長 | 166M SDR 104M DDR | <= 128MB |
| 八角SPIナンド | ノルナル | グレード | 8x6B 24BALL TFBGA(アネックス6B) | 120M DDRの | 128MB~512MB |
| 八角SPIノル | おすすめ | グレード | 8x6B 24BALL TFBGA(アネックス6B) | 200M DDRの | <= 128MB |

注:

- EMMCは大容量、比較的高い安定性と高速な読み書きを提供していますが、デバイスごとにコストがかかるため、より大きなパッケージを使用し、より大きな初期化のオーバーヘッド、通常はミリ秒の数百を持っています。
- SPI NANDは、NORフラッシュよりも小型パッケージ、低ユニットコスト、大容量を提供します。ただし、ECCおよびストレージ管理アルゴリズムの要件は、読み取り/書き込み性能と安定性を一般的に平均レベルに制限します。
- SPI NORは、小型パッケージ、高安定性、低ユニットコスト、ソフトウェアの初期化オーバーヘッドを提供しています。その読み込み速度は、特に小さいファームウェアでは良好ですが、連続転送はEMMCよりも遅くなり、デバイスコストが大きい容量で高くなります。
- MLC/TLC PP NANDはFTLに依存しているため、NandCコントローラはより多くのチップ領域を占め、多くのピンを必要としています。RKは近年PP NANDインタフェースを段階的に廃止しています。 したがって、小型容量ストレージはSPIフラッシュを意味し、MLC / TLC PP NANDは上記のテーブルから省略されています。
- 価格は、装置ごとの価格です。MB当たりのコストは容量が増加するにつれて減少します。

### 2.4 一般的なフラッシュパッケージ {#24-common-flash-packages}

複数のパッケージの比較:

<!-- Chinese baseline PDF p.9 -->

![2.4 一般的なフラッシュパッケージ:元の英語ソース、ページ10](/docs/rockchip-storage-application/assets/en-p010-figure-01.webp)

*2.4 一般的なフラッシュパッケージ:元の英語ソース、10*

![2.4 一般的なフラッシュパッケージ:元の英語ソース、ページ11](/docs/rockchip-storage-application/assets/en-p011-figure-01.webp)

*2.4 一般的なフラッシュパッケージ:元の英語ソース、ページ11*

一般的なSLC NAND / SPIフラッシュパッケージ:

<!-- Chinese baseline PDF p.10 -->

![2.4 一般的なフラッシュパッケージ:元の英語ソース、ページ11](/assets/localized/figures/en/863be94ba17a71405814.webp)

*2.4 一般的なフラッシュパッケージ:元の英語ソース、ページ11*

パッケージの紹介

<!-- Chinese baseline PDF p.11 -->

### 2.5 フラッシュ価格 {#25-flash-prices}

| ストレージタイプ | 容量: | 価格 (USD) |
| --- | --- | --- |
| ピンパンド | 1Gbits QPI 消費者 | 0.53 |
| ピンパンド | 2QPIコンシューマーをGbits | 0.75 |
| ピンパンド | 4Gbits QPI 消費者 | 1.7 |
| SPI NAND(連続読み取りモードのコンポーネント選択を制限) | 同じ容量の装置と比較される | 約+30% |
| PP | 1Gbits QPI 消費者 | 0.6 |
| PP | 2QPIコンシューマーをGbits | 1.7 |
| PP | 4Gbits QPI 消費者 | 3.8 |
| ノル | 32Mbits QPI 消費者 | 0.15 |
| ノル | 64Mbits QPIコンシューマー | 0.19 |
| ノル | 128Mbits QPI 消費者 | 0.35 |
| ノル | 256Mbits QPIコンシューマー | 1.0 |
| ノル | 512Mbits QPIコンシューマー | 2.5 |
| ノル | 1Gbits QPI 消費者 | 5.5 |
| ノル | 2QPIコンシューマーをGbits | 11.5 |
| ノル | 256Mbits OPI 自動 | 2.1 |
| ノル | 512Mbits OPI 自動 | 3.6 |

注:

- 上記価格は、特定のメーカーからの市場引用であり、顧客の通信のためのマークアップを除外します。
- ストレージタイプと、同じタイプの容量で価格の上昇傾向の違いを主に示しています。

<!-- Chinese baseline PDF p.12 -->

### 2.6 NANDの基本原則 {#26-basic-principles-of-nand}

一般的なSLC NAND構造を使用して、NANDフラッシュ配列の物理的構造は、例として:

![2.6 NANDの基本原則:元の英語ソース、13ページ](/docs/rockchip-storage-application/assets/en-p013-figure-01.webp)

*2.6 NANDの基本原則:原文の英語ソース、13ページ*

注:

- SLC NANDは、通常1024、2048または4096の複数のフラッシュブロックで構成されています。 図は2048ブロックを示しています。
- ブロックは最小消去ユニットです。 SLC NANDブロックは通常128KBまたは256KBです。 消去は論理0を1に変えます。
- ブロックは通常64ページが含まれています。一部のデバイスは128ページまでです。
- このページは、NANDプログラミング/読み取りユニットです。 SLC NANDページサイズは通常、2KBまたは4KBです。 プログラミングは論理1〜0に変更します。
- 論理0と1は、各ビットセルの物理的に電圧レベルです。

フローティングゲートで実装されたSLC NANDを使用する例は次のとおりです。

<!-- Chinese baseline PDF p.13 -->

![2.6 NANDの基本原則:元の英語ソース、14ページ](/docs/rockchip-storage-application/assets/en-p014-figure-01.webp)

*2.6 NANDの基本原則:原文の英語ソース、14ページ*

内部フローティングゲートは、フラッシュが実際にデータを格納する場所です。 制御ゲートおよび基板に適用された電圧は、充電が入るか、フローティングゲートを葉かを決定します。 論理0または1は、保存された充電電圧が特定の閾値Vを超えたかどうかによって異なります。

- NANDプログラミングは、制御ゲートに高圧を塗布することにより、浮遊ゲートを充電します。 Vth の上、0 を表します。
- データの保持: 高圧下および消去なしで残っている浮遊ゲートを、電場とゲート間の基質は時間の上の段階的な充満損失を引き起こします。
- P/Eサイクル:プログラム/消去サイクルが増加するにつれて、フローティングゲートと基板の年齢の間の酸化物は、充電保持に影響を与えます。
- NAND の消去は高い基質電圧を加えることによって浮遊ゲートを排出します。 Vth の下では、それは 1 を表します。

ワードラインとビットライン設計:NAND細胞の数千を効率的に充電/排出するために、補助Bitline / Wordline回路が使用されます。セルは、シリーズに接続してNAND文字列を形成します。 文字列はビットラインとソースコードで終了します。 各セルコントロールゲートはWordlineに接続します。 同じWordlineによって制御されるセルは論理ページを形成します。 一緒に、そのセルは基板を共有し、最小消去ユニットはブロックです。

<!-- Chinese baseline PDF p.14 -->

![2.6 NANDの基本原則:元の英語ソース、ページ15](/docs/rockchip-storage-application/assets/en-p015-figure-01.webp)

*2.6 NANDの基本原則:オリジナル英語ソース、ページ15*

![2.6 NANDの基本原則:元の英語ソース、ページ15](/docs/rockchip-storage-application/assets/en-p015-figure-02.webp)

*2.6 NANDの基本原則:オリジナル英語ソース、ページ15*

<!-- Chinese baseline PDF p.15 -->

ビットラインのイメージの源。 基本的なSLC/MLC/TLC/QLCの原則:ビットラインは充満を制御し、そして排出し、従ってビット細胞のレベル。 制御充満量はまた別のレベルを表現するために1ビット細胞を可能にします:

- SLC (単体レベルセル): 1 ビット/セル、2 ロジック レベル 0/1。
- MLC:2ビット、4レベル0〜3。
- TLC: 3ビット、8レベル0〜7。
- QLC:4ビット、16レベル0〜15。

![2.6 NANDの基本原則:元の英語ソース、ページ16](/docs/rockchip-storage-application/assets/en-p016-figure-01.webp)

*2.6 NANDの基本原則:原文の英語ソース、16ページ*

インターネットから発信される画像

ビットセルの充電貯蔵障害はビットフリップを引き起こします。 NANDの物理的な構造は、プログラム/消去摩耗からの充電/物理的な老化の間に不安定な電圧を意味します。 論理レベルは、変更し、ビットフリップを生成することができます。 ユーザーは、誤ったデータ、異常なファームウェアの動作またはファイルシステム破損を見ることができます。 NAND製品では、デバイス寿命を延ばすために異なる強度のECCアルゴリズムを組み込んでおり、堅牢性を改善します。

NAND製品特性は、これらの物理的原則に従う:

- アウト・オブ・プレース・アップデート:NANDプログラミングは1から0までしかセルを変えます。そのため、再プログラミングの前に消去が必要です。プログラミングはページ上で動作し、消去は複数のページを含むブロックで動作します。同じ物理的位置で同じ論理アドレスをUpdatingは、すべての更新に消去する必要があります。消去は時間がかかりますし、フラッシュを着用しているため、FTLは一般的に新しい場所に更新されたデータをマップします。

<!-- Chinese baseline PDF p.16 -->

- 限られたP / E持久力:各NANDブロックは、有限の消去サイクル制限を持っています。十分な消去がブロックが不安定になり、書面によるデータはエラーが発生し、消去が失敗する可能性があります。 古いプロセスSLC NANDは一般的に100Kサイクルに達し、製造コストを削減するために導入された新しいプロセスは、より低い耐久性を有する可能性があります。
- パフォーマンスの向上:機械的なディスクとは異なり、フラッシュは機械的メカニズムを持っていませんか、要件を求めるので、アドレスアクセスオーバーヘッドはどこでも似ています。 SSDランダム読み取り性能は、したがって、機械的なディスクのそれよりもはるかに優れています。 これは、同様にランダムでシーケンシャルアクセス速度を示唆しているが、フラッシュはキャッシュ操作をサポートしています: シーケンシャルリードは、事前に内部レジスタに次のページをフェッチすることができます、より速く応答します。 したがって、シーケンシャルアクセスはランダムアクセスよりも高速です。
- 不要な読み取り/書き込み速度:電子をフローティングゲート(ライティング)に注入すると、電場状態(読み込み)を検出するよりも時間がかかります。そのため、FTLは書き込みと消去を最小限に抑えるよう努めます。

### 2.7 北の原則 {#27-basic-principles-of-nor}

NORは、NANDと同様の原則に従い、これらの主な違いを伴います。

- ビットセル機構は似ていますが、各セルの両端はビットラインとソースラインに直接接続します。 これはより安定しています。そのため、NORは一般的に物理的な老化を対抗するためにECCを必要としませんが、非常にまれなビットフリップは可能です。 周囲の回路はより複雑で、同じ容量でダイを高価にします。
- ブロック/ページサイズはNANDと異なる。
- 通常の消去ユニットは、それぞれブロックとセクタ、64KBと4KBです。
- 通常の基本プログラミングユニットは256Bです。

### 2.8 ECCのNAND依存性 {#28-nand-dependency-on-ecc}

RK の統合:

| デバイスタイプ | ホストコントローラ | ECC 提供: |
| --- | --- | --- |
| EMMC | ホストECCが不要 | EMMC装置 |
| SPI ナンド | ECC なし | SPI 否定的な装置 |
| SLC のナンド | Nand V6は16ビットECCを使用します | NandC のコントローラー |
| MLC TLC のナンド | ナンドV9は16ビット以上のECCを使用します | NandC のコントローラー |

注:SLC NAND デバイスには ECC が含まれている。その他の PP NAND デバイスは ECC を統合せず、コントローラ ECC に依存します。

### 2.9 NANDの工場悪いブロック {#29-factory-bad-blocks-in-nand}

NANDフラッシュの物理的特性のために、製造は工場の悪いブロックの比率を可能にします。工場の悪いブロックのマーカーは指定されたフラッシュエリアに書かれています、通常最初の予備バイト(またOOB区域と呼ばれる)。これらのマーカーは通常破壊されなければなりません。W25N01GV SPI NANDは例外です。

<!-- Chinese baseline PDF p.17 -->

### 2.10 NANDの耐久性およびECCの間違い {#210-nand-endurance-and-ecc-errors}

NANDフラッシュ耐久は通常、P/E(消去/書き込み)サイクルによって特徴付けられます。デバイスは特定のカウント後に失敗する場合があります。 ソーステストでは、一部の低品質のデバイスは30Kサイクルの周りの異常を示しました。 このメーカー仕様と異なる場合は、診断用のメーカーに連絡することをお勧めします。

人生の終わりの近く、通常警告は下記のものを含んでいます:

- 読み取りデータビットフリップはリフレッシュが必要なレベルに達する。
- データは有効であり、動作が正常である。

NAND寿命を超えて、次のような異常があります。

- 読み取りデータビットフリップはリフレッシュが必要です。データは有効であり、動作が正常です。
- データのレポートを読んで ECC が失敗します: データが無効です。 低レベルのレトリートは、高いスレッド CPU の使用率を引き起こす可能性があります。
- 部分的なデータの損失は上層の欠陥につながります。
- 消去/書き込み障害: ブロックは、使用やデータの紛失に影響を与えずに悪いマークされています。

### NAND FTLアルゴリズムにおける2.11キー技術 {#211-key-technologies-in-nand-ftl-algorithms}

- アドレスマッピング:フラッシュデバイスは、NANDフラッシュとFTLを含む黒いボックスです。アプリケーションは、すべての論理アドレスの最新のデータ位置を追跡しながら、FTLが物理的なアドレスにマップする、論理的なアドレスを使用します。
- ゴミ収集:データが書かれていると、ブロック内のデータが無効になります。有効なデータは移動され、ブロックは新しいデータを受信するために消去されます。
- 摩耗のレベリングと悪いブロック管理:各ブロックはP / Eの持久力が限られています。 ブロックによっては、使用が厳しくならず、破損する可能性があるため、アクセスされていないブロックは接触しなくなることがあります。 FTLは、ゴミ収集とブロック解除プール管理を使用してバランスをとります。 理想的には、すべてのブロックは、着用しきい値にまとめられます。 フラッシュには工場の悪いブロックと追加のブロックが使用中に劣化する可能性があるため、FTLは、不安定なブロックを避け、安定した場所への保存ブロックからデータを迅速にコピーします。

### 2.12 NANDソリューションの進化(PP NANDとSPI NAND) {#212-evolution-of-nand-solutions-pp-nand-and-spi-nand}

- 早期RK製品では、クローズドソースFTLソリューションのrkflashのみをサポートしました。主にRK3326、RK3308、RV1108。
- UBIFS、MTD、プログラマベースのフラッシュは、MTDストレージドライバフレームワークが必要です。
- このアプローチのドライバ、アルゴリズム、ファイルシステムがオープンソースであるRK3308から始まり、したがって、MTDオープンソースソリューションとして、社内で区別されます。
- RK3308は低レベルドライバを供給します。 利用可能な顧客は、上層を自分で統合することができます。
- RK3308製品チームは、PP SLC NAND MTDオープンソースソリューションのSDK構成を以前に提供しました。
- SDK は、MTD オープンソースに完全にアクセスし、より詳細なサポートとガイダンスで動作します。

<!-- Chinese baseline PDF p.18 -->

RV1126、RK3568および後破片。

### 2.13 フラッシュホストコントローラ {#213-flash-host-controllers}

#### 2.13.1 SFC コントローラー {#2131-sfc-controller}

シリアルフラッシュコントローラー(SFC)は、チップシステムとシリアルNOR/NANDフラッシュデバイス間でデータ転送を制御します。 フィーチャー:

- SPI NORとSPI NANDのサポート
- 1-、 2-および4ワイヤーSPI NORの転送。
- DMA転送。

#### 2.13.2 FSPIコントローラー {#2132-fspi-controller}

FSPI(フレキシブルシリアル周辺インターフェース)は、フレキシブルなシリアルトランスファーコントローラと新しいSFC設計です。 対応するデバイスの変化範囲を反映するために、その名前が変更されました。 主な特長:

- SPI NOR、SPI NAND、SPI プロトコール PSRAM、SRAM。
- 1-、 2-および4ワイヤーSPI NORの転送;版8および後でサポート8ワイヤーDDRの移動。
- XIP技術。
- DMA転送。

#### 2.13.3 NandC コントローラ {#2133-nandc-controller}

NANDCは、NANDフラッシュとメインチップ間でデータを転送し、AHB-busマスターとして直接転送をサポートしています。 RKは、主に異なるアプリケーション用の2つのバージョンを持っています。 豊富な統合NandC V9と簡略化、小型エリアNandC V6。 チップは、一般的に、市場位置に応じてNandCバージョンを選択します。 NandC V6はSLC NANDだけを支え、通常は小さい容量の貯蔵プロダクトのために、一般に512MBの下のSLC NAND使用されます。NandC V9はMLCおよびTLCを支え、より大きい容量の貯蔵プロダクトを提供できます。

#### 2.13.4汎用SPIインターフェース {#2134-general-purpose-spi-interface}

FSPIは専用のSPIフラッシュインターフェースです。RK SoCsは、外部SPIフラッシュを接続できる汎用SPIインターフェイスも一般的にありますが、これらのインタフェースのデバイスは通常bootdevとして機能しません。

### 2.14 SPIフラッシュ出力遅延統計 {#214-spi-flash-output-delay-statistics}

概要:

<!-- Chinese baseline PDF p.19 -->

|  | 1.8 V | 3.3 V | 1.65-3.6 |
| --- | --- | --- | --- |
| FORESEE |  | < 8 ns |  |
| BIWIN |  | < 9 ns |  |
| ドシリコン | <10 ns | <8 ns |  |
| ESMT |  | <8 ns |  |
| 東芝 |  | <6 ns |  |
| WINBONG |  | <7 ns |  |
| MXIC |  | <8 ns |  |
| MXIC (SPI NOR) の特長 |  |  | <12 ns(30 pf)<10 ns(15 pf) |

注意:実際のデバイスデータシートを参照して下さい。この表は参考のためだけです。

<!-- Chinese baseline PDF p.20 -->

## 3. . ストレージデバイス検証 {#3-storage-device-validation}

### 3.1 SLC NAND/SPI NAND/SPI NOR検証の概要 {#31-overview-of-slc-nandspi-nandspi-nor-validation}

検証説明:小型容量デバイスは比較的安定しており、一般的にメインコントローラとの良好な互換性があります。 ほとんどのため、機能検証のみを受け取ります。 それらの信頼性と安定性は、主に広範なメーカーのテストやレポートに依存しています。

**1.** 機能検証

**2.** 基本的なプロダクト サイクルの信頼性の検証

**3.** ソフトウェアの互換性と安定性の確認

| ストレージタイプ | 機能検証 | デバイス信頼性検証 | ソフトウェアの互換性と安定性検証 |
| --- | --- | --- | --- |
| SPI ノル | Y | N*1 | N |
| SPI ナンド | Y | Y | TBD*2の特長 |
| SLC のナンド | Y | N*3 | TBD*2の特長 |

注:

**1.** SPI NORは、比較的安定して互換性があり、境界線動作が非常に大きなテストボリュームを必要とするため、機能検証のみを受け取ります。信頼性と安定性は、コンポーネントメーカーによって保証されます。

**2.** TBD: 対応するテストは、主要な互換性変更や大幅に更新されたストレージドライバのバージョンを持つデバイスのみ実行されます。 通常、これらのテストは実行されません。

**3.** SLC NANDの場合、EPCはRK NANDコントローラによって主に提供され、最大16bit / 1KBの補正を行います。 これは、大規模な冗長性と安定性を提供し、さらなるデバイス信頼性検証が行われません。 信頼性と安定性はメーカーによって保証されます。

検証方法:

**1.** 機能検証: コントローラーの互換性、システム起動の成功、通常の基本機能および10ループの渡されたフラッシュの圧力テスト。

**2.** 装置信頼性検証。保持テスト:P/Eサイクルの一定の割合を適用した後、高温バーンインテストを実行して製品寿命をシミュレートします。

**3.**ソフトウェアの互換性と安定性のための期待できない電源損失検証;実際の製品のテストをお勧めします。

パワー損失テスト:

- 一度に電力を切って下さい。
- 電源オン後にLinuxにブートします。
- 動力を与えられた操作の間に、絶えず比較なしでddと読み書きして下さい、主にFTLのデータ移行の完全性をテストして下さい。

<!-- Chinese baseline PDF p.21 -->

これからも7日間、ほとんどの製品に最も必要なニーズを打ち合わせる。約10Kの読み取り/書き込み操作と10,000枚のパワーカット。

### 3.2 RKフラッシュサンプルの放出要件の概要 {#32-overview-of-rk-flash-sample-submission-requirements}

#### 3.2.1 検証前提条件 {#321-validation-prerequisites}

一般的な情報:

**1.**小型容量の貯蔵はSLC PP NAND、SPI NANDおよびSPIのフラッシュを含んでいます。

**2.** 現在販売中の主流デバイスの提出を優先します。

**3.** このチャネルは、ドライバーを検証します。現在、ビジネス関連の推奨事項を提供していません。

**4.** 大容量ストレージサポートリストは、1～2ヶ月ごとに更新されます。実際のデバイス検証時間は異なりますが、リストの更新前に確認が完了します。

**5.** 対応するデバイスデータシートと共に10個以上を提出してください。

**6.** お客様が急に必要とされている機器を優先します。

SPI NANDの特別なメモ:

**1.** デバイスには、独自のECCモジュールが含まれている必要があります。 RKコントローラはECCモジュールを組み入れていないため、サポートされていないものもあります。

**2.** フラッシュテールに悪玉ブロックが連続していなければならず、尾の悪いブロックテーブル情報が破損します。もしこの解決できない場合は、デバイスはサポートできません。

**3.** 奇数のプレーンブロックは、平面選択ビットなしで選択可能でなければなりません。一部のデバイスは2面構造を使用し、送信されたアドレスで平面選択ビットを要求して、オッズプレーンデータを選択する必要があります。そのようなデバイスには、RKプラットフォームの互換性の問題がドライバの適応を必要としており、推奨されていません。

SPI NORの特別ノート:

**1.** SPI NORは、200usよりもtRSTの短距離を必要とします。

#### 3.2.2 検証手順 {#322-validation-procedure}

内部機能および応力テストは装置とコントローラー間の互換性を確かめます。装置安定性および圧力テスト性能は製造業者の指定の従事者によって残ります。検証は代表的なプラットホームだけで行います。RKの小さい容量の貯蔵のコントローラーは多用性があるIPを使用します、従ってRK3568の点検は対応するコントローラーとのSoCsをカバーします。例えば、RK3568で確認されるSPI NANDはRV1126およびRK3308と互換性があります。

#### 3.2.4 顧客のパッチ配達 {#324-customer-patch-delivery}

新しいフラッシュコンポーネント、特にSPIフラッシュは、通常、認証後にソースコードパッチが必要です。 ドライバーサポートが必要な顧客は、RK Redmineフィードバックプラットフォームで問題点を上げるべきです。 パッチパッケージはオンラインで提供されます。

<!-- Chinese baseline PDF p.22 -->

## 4. . デバイス起動フロー {#4-device-boot-flow}

起動プロセスは、システム電源オンから完了した起動までのソフトウェアシーケンスです。次の図は、Linuxのスタートアップを示しています。

![4. . デバイス起動フロー:元の英語ソース、ページ24](/docs/rockchip-storage-application/assets/en-p024-vector-01.webp)

*2. . デバイス起動フロー:元の英語ソース、24ページ*

<!-- Chinese baseline PDF p.23 -->

### 4.1 RK SoC BOOTROMブートサポート {#41-rk-soc-bootrom-boot-support}

| チップ | Emmc ブート | ナンドブート | SPI の NAND のブート | SD のブート | SPI NORブート |
| --- | --- | --- | --- | --- | --- |
| RV1108 | Y | Y | Y | Y | Y |
| RV1126/RV1109 | Y | Y | Y | Y | Y |
| RK2108 | Y | N | N | N | Y |
| RK2206 | Y | N | N | Y | Y |
| RK3036 | Y | Y | Y | Y | Y |
| RK3126C | Y | Y | Y*1 | Y | Y |
| RK3128 | Y | Y | Y | Y | Y |
| RK3229 | Y | Y | Y*1 | Y | Y |
| RK3288 | Y | Y | Y | Y | Y |
| RK3308 | Y | Y | Y | Y | Y |
| RK3326/PX30 | Y | Y | Y*1 | Y | Y |
| RK3328 | Y | N | Y*1 | Y | Y |
| RK3368/PX5 | Y | Y | Y*1 | Y | Y*1 |
| RK3399 | Y | N | Y*1 | Y | Y |
| RK3568/RK3566 | Y | Y | Y | Y | Y |
| RK3588 | Y | N | Y | Y | Y |
| RV1106/RV1103 | Y | N | Y | Y | Y |
| RK3528 | Y | N | Y | Y | Y |
| RK3562 | Y | N | Y | Y | Y |

※1:チップハードウェアでサポートしているが、SDK開発パッケージでは対応しておりません。

<!-- Chinese baseline PDF p.24 -->

### 4.2 RK SoCストレージインターフェイス仕様 {#42-rk-soc-storage-interface-specifications}

| AP | NANDC | SPI0 | SPI1 | SPI2 | SFC | SD | SDIO | EMMC | USB0 | USB1 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| RK3188 | 60bits MLC SLCの | ブート |  | - | - | SD 3.0 の | ドミオ 3.0 | SD50 DDR50 | 2.0 ホスト | 2.0 OTG(オタク) |
| RK3128 | 60bits MLC SLCの |  | - | - | ブート | SD 3.0 の | ドミオ 3.0 | SD50 DDR50 | 2.0 ホスト | 2.0 OTG(オタク) |
| RK3126 | 60bits MLC SLCの |  | - | - | ブート | SD 3.0 の | ドミオ 3.0 | SD50 DDR50 | 2.0 ホスト | 2.0 OTG(オタク) |
| RK3036 | 60bits MLC SLCの |  | - | - | ブート | SD 3.0 の | ドミオ 3.0 | SD50 DDR50 | 2.0 ホスト | 2.0 OTG(オタク) |
| RK3288 | 60bits MLC SLCの |  |  | ブート | - | SD 3.0 の | ドミオ 3.0 | HS200 | 2.0 ホスト | 2.0 OTG(オタク) |
| RK3399 | - | - | ブート | - | - | SD 3.0 の | ドミオ 3.0 | HS400 HS200 | 3.0 OTGタイプC | 3.0 OTGタイプC |
| RK3368 | 60bits MLC SLCの |  |  |  | ブート | SD 3.0 の | ドミオ 3.0 | HS200 | 2.0 ホスト | 2.0 OTG(オタク) |
| RK3228 RK3229 | 60bits MLC SLCの | ブート | - | - | - | SD 3.0 の | ドミオ 3.0 | HS200 | 2.0 ホスト | 2.0 OTG(オタク) |
| RK3328 | - |  |  | ブート |  | SD 3.0 の | ドミオ 3.0 | HS200 | 2.0 ホスト | 電圧:3.0 |
| RK3228H | - |  |  | ブート |  | SD 3.0 の | ドミオ 3.0 | HS200 | 2.0 ホスト | 電圧:3.0 |
| RK3128X | 60bits MLC SLCの | ブート | - | - | - | SD 3.0 の | ドミオ 3.0 | SD50 DDR50 | 2.0 ホスト | 2.0 OTG(オタク) |
| RV1107 RV1108 | 16ビットSLC |  |  |  | ブート | SD 3.0 の | ドミオ 3.0 | HS200 | - | 2.0 OTG(オタク) |
| RV1109 RV1126 | 16ビットSLC |  |  |  | ブート | SD 3.0 の | ドミオ 3.0 | HS200 | - | 2.0 OTG(オタク) |
| RK3308 | 16ビットSLC |  |  |  | ブート | SD 3.0 の | ドミオ 3.0 | HS200 |  |  |
| RK3326 | 70bit TLC MLC SLCの |  |  |  | ブート | SD 3.0 の | ドミオ 3.0 | HS200 |  |  |
| RKPX3 | 60bits MLC SLCの | ブート |  | - | - | SD 3.0 の | ドミオ 3.0 | SD50 DDR50 | 2.0 ホスト | 2.0 OTG(オタク) |
| RKPX3SE | 60bits MLC SLCの |  |  |  | ブート | SD 3.0 の | ドミオ 3.0 | SD50 DDR50 |  |  |
| RKPX5 | 60bits MLC SLCの |  |  |  | ブート | SD 3.0 の | ドミオ 3.0 | HS200 | 2.0 ホスト | 2.0 OTG(オタク) |
| RKPX30 | 70bit TLC MLC SLCの |  |  |  | ブート | SD 3.0 の | ドミオ 3.0 | HS200 |  |  |
| RK1608 | - | ブート | - | - | - | - | - | - |  |  |
| RK1808 | - |  |  |  | ブート | - | - | HS200 |  |  |

<!-- Chinese baseline PDF p.25 -->

| AP | NANDC | SPI0 | SPI1 | SPI2 | SFC | SD | SDIO | EMMC | USB0 | USB1 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| RK3568 RK3566 | 70bit TLC MLC SLCの |  |  |  | ブート | SD 3.0 の | ドミオ 3.0 | HS200 | 2.0 ホスト | 電圧:3.0 |
| RK3588 | - | - | - | - | ブート | SD 3.0 の | ドミオ 3.0 | HS400 | 2.0 ホスト | 電圧:3.0 |
| RV1106/RV1103 | - | - | - | - | ブート | SD 3.0 の | - | HS50 |  |  |
| RK3528 | - | - | - | - | ブート | SD 3.0 の | ドミオ 3.0 | HS400 | 2.0 ホスト | 電圧:3.0 |
| RK3562 | - | - | - | - | ブート | SD 3.0 の | ドミオ 3.0 | HS400 | 2.0 ホスト | 電圧:3.0 |

注:SPIxまたはSFCテーブルのエントリの「ボット」は、BOOTROMがSPI / SFCインターフェイスから起動できることを意味します。

### 4.3 BOOTROMの流れ {#43-bootrom-flow}

RK チップが電源を入れた後、最初の実行されたコードは、チップに統合される不変なマスクコードです。AP と MCU の両方が統合されます。BOOTROM は最初に実行され、周辺ストレージを検出し、ローダーコードをロードします。プローブの注文はチップによって異なります。次のフローチャートは 1 つの BOOTROM ブート例です。

![4.3 BOOTROM フロー:元の英語ソース、ページ 28](/docs/rockchip-storage-application/assets/en-p028-vector-01.webp)

*4.3 BOOTROM フロー:原発の英語ソース、28ページ*

![4.3 BOOTROM フロー: 原発の英語ソース、29ページ](/docs/rockchip-storage-application/assets/en-p029-vector-01.webp)

*4.3 BOOTROM フロー:原発の英語ソース、29ページ*

<!-- Chinese baseline PDF p.27 -->

注:

- 一部のチップは、ストレージBOOTROMプローブを選択するには、異なるACDキー入力レベルを使用します。 そのプローブが失敗した場合、デバイスはマスクモードを直接入力します。
- ストレージ検出は、デバイス ID を読み取り、外部デバイスが現在確認されます。
- 有効なファームウェアがデバイスに検出されていない場合、マスクロームモードはUSB/UARTなどの指定されたインタフェースでファームウェアのダウンロードを待ちます。すべてのチップはUSB / UARTのアップグレードをサポートしています。

<!-- Chinese baseline PDF p.28 -->

各破片のためのBOOTROMのブートの発注

| AP | ナンバー1 | ナンバー2 | ナンバー3 | ナンバー4 | ナンバー5 | ナンバー6 |
| --- | --- | --- | --- | --- | --- | --- |
| RK3188 | SD0 | NAND | SPI NOR(SPI0) | SPI の NAND (SPI0) | EMMC | USB |
| RK3128 | NAND | EMMC | SPI NOR(SFC) の特長 | SPI の NAND (SFC) | SD0 | USB |
| RK3126(B) | NAND | EMMC | SPI NOR(SFC) の特長 | SPI の NAND (SFC) | SD0 | USB |
| RK3036 | NAND | EMMC | SPI NOR(SFC) の特長 | SPI の NAND (SFC) | SD0 | USB |
| RK3288 | NAND | EMMC | SPI NOR(SPI2) | SPI の NAND (SPI2) | SD0 | USB |
| RK3399 | SPI NOR(SPI2) | SPI の NAND (SPI2) | EMMC | SD0 | USB | -- |
| RK3368 | NAND | EMMC | SPI NOR(SFC) の特長 | SPI の NAND (SFC) | SD0 | USB |
| RK3228/9 | NAND | EMMC | SPI NOR(SPI2) | SPI の NAND (SPI2) | SD0 | USB |
| RK3328 | EMMC | SPI NOR(SPI2) | SPI の NAND (SPI2) | SD0 | USB | -- |
| RK3228H | EMMC | SPI NOR(SPI2) | SPI の NAND (SPI2) | SD0 | USB | -- |
| RK3128X/H | NAND | EMMC | SPI NOR(SPI2) | SPI の NAND (SPI2) | SD0 | USB |
| RV1107/8 | NAND | EMMC | SPI NOR(SFC) の特長 | SPI の NAND (SFC) | SD0 | USB |
| RV1109 | SPI NOR(SFC) の特長 | SPI の NAND (SFC) | NAND | EMMC | SD0 | USB |
| RV1126 | SPI NOR(SFC) の特長 | SPI の NAND (SFC) | NAND | EMMC | SD0 | USB |
| RK3308 | NAND | EMMC | SPI NOR(SFC) の特長 | SPI の NAND (SFC) | SD0 | USB |
| RK3326 | NAND | EMMC | SPI NOR(SFC) の特長 | SPI の NAND (SFC) | SD0 | USB |
| RKPX3 | SD0 | NAND | SPI NOR(SPI0) | SPI の NAND (SPI0) | EMMC | USB |
| RKPX3SE | NAND | EMMC | SPI NOR(SFC) の特長 | SPI の NAND (SFC) | SD0 | USB |
| RKPX5 | NAND | EMMC | SPI NOR(SFC) の特長 | SPI の NAND (SFC) | SD0 | USB |
| RKPX30 | NAND | EMMC | SPI NOR(SFC) の特長 | SPI の NAND (SFC) | SD0 | USB |
| RK1608 | SPI SLAVEの特長 | SPI NOR(SPI2) | SPI の NAND (SPI2) | -- | -- | -- |
| RK1808 | SPI SLAVEの特長 | SPI NOR(SFC) の特長 | SPI の NAND (SFC) | EMMC | USB | -- |
| RK3399PRO | SPI NOR(SPI2) | SPI の NAND (SPI2) | EMMC | SD0 | USB | -- |
| RK3568 | SPI NOR(SFC) の特長 | SPI の NAND (SFC) | NAND | EMMC | SD0 | USB |
| RK3566 | SPI NOR(SFC) の特長 | SPI の NAND (SFC) | NAND | EMMC | SD0 | USB |
| RK3588 | SPI NOR(SFC) の特長 | SPI の NAND (SFC) | EMMC-- | SD0 | USB |  |
| RV1106/RV1103 | SPI NOR(SFC) の特長 | SPI の NAND (SFC) | EMMC-- | SD0 | USB/UART |  |
| RK3528 | SPI NOR(SFC) の特長 | SPI の NAND (SFC) | EMMC-- | SD0 | USB |  |
| RK3562 | SPI NOR(SFC) の特長 | SPI の NAND (SFC) | EMMC-- | SD0 | USB |  |

<!-- Chinese baseline PDF p.29 -->

### 4.4 プレローダーフロー {#44-pre-loader-flow}

RK SDK ビルドは、通常 MiniloaderAll.bin イメージを生成します。これは 2 つの主な機能を持っています。ファームウェアの書き込みと IDB イメージの焼却を導くこと。IDB イメージは、MiniloaderAll.bin からパッケージ化されている効果的なイメージで、また idblock と呼ばれ、最終的にフラッシュするように書かれています。 通常、ddr.bin をプリローダーイメージでパッケージ化します。一部のチップは追加の機能イメージをサポートしています。現在、ソースの 3 つの主要なプレローダータイプがあります: クローズドローダと SPLA と UPLA をロードします。

#### 4.4.1 ミニローダー {#441-miniloader}

はじめに:ミニローダーはRKクローズドソースプレローダーファームウェアで、通常ddr.binとusbplug.binをloader.binとしてパッケージ化し、次の構造でパッケージ化されています。

![4.4.1 ミネーター: 原発の英語ソース、31ページ](/docs/rockchip-storage-application/assets/en-p031-figure-01.webp)

*4.4.1 オリジナルイングリッシュソース、31ページ*

コメント:

**1.** ddr.bin:DDRの初期化ファームウェア、省略された471。

**2.** usbplug.bin:ファームウェアの燃焼を導くためのランタイムファームウェア, 略した 472.

**3.** miniloader.bin: クローズドソースプレローダーファームウェア。

**4.** MiniloaderAll.bin:SDK-ワイド標準ファイル名、対応するチップのloader.binを実際にパッケージ化しました。

**5.** アップグレード中、RK ツールは loader.bin から idblock.bin を抽出し、複数のバックアップを更新し、維持します。

**6.** idblockのパッケージ ddr.bin は、プレローダーで; クローズドソースの変種では、プレローダーは miniloader.bin を意味します。

<!-- Chinese baseline PDF p.30 -->

rkbinリポジトリを使用してパッケージのMiniloader。 RK3308では、SDK rkbinディレクトリを入力し、rk3308_loader_v1.xx.1xx.binを生成します。

```text
./tools/boot_merger ./RKBOOT/RK3308MINIALL.ini .
./tools/boot_merger ./RKBOOT/RK3308MINIALL_WO_FTL.ini . /* 尾缀为 _WO_FTL ⽂件、为开源存储⽅案选
⽤的 Pre Loader，⽂件系统选择ubifs或者jaffs2 */
./tools/boot_merger ./RKBOOT/RK3326MINIALL_SLC.ini . /* 尾缀为 _SLC ⽂件、为⼩容量存储（SLC
Nand、SPI Nand、SPI Nor）⽅案专⽤的 Pre Loader，内带rk ftl算法，不⽀持ubifs */
```

BOOTROM と同様に、Pre Loader は異なるストレージ周辺機器をプローブし、さまざまなストレージタイプをサポートしています。

![4.4.1 ミネーター: 原発の英語ソース、32ページ](/docs/rockchip-storage-application/assets/en-p032-vector-02.webp)

*4.4.1 オリジナルイングリッシュソース、32ページ*

コードがクローズされたソースなので、起動順自体は変更できません。

ブートの流れ:

![4.4.1 ミネーター: 原発の英語ソース、33ページ](/docs/rockchip-storage-application/assets/en-p033-vector-01.webp)

*4.4.1 オリジナルイングリッシュソース、33ページ*

<!-- Chinese baseline PDF p.31 -->

#### 4.4.2 u-boot spl {#442-u-boot-spl}

チップサポートについては、Rockchip開発-ガイド-UBoot-nextdev-CNを参照してください。 NANDとSPI NANDのサポートは、FTLなしでオープンソースNANDドライバのみを使用しており、 UBIFSが推奨されます。

導入:

![4.4.2 u-boot spl:元の英語のソース、ページ34](/assets/localized/figures/en/c65067f8aa2575333a5a.webp)

*4.4.2 u-boot spl: 元の英語のソース、ページ 34*

コメント:

**1.** ddr.bin:DDRの初期化ファームウェア、省略された471。

**2.** usbplug.bin:ファームウェアの燃焼を導くためのランタイムファームウェア, 略した 472.

**3.** spl.bin: U-Boot のソースからビルドされた SPL ファームウェアは、U-Boot ディレクトリの spl/u-boot-spl.bin として出力されます。

**4.** MiniloaderAll.bin:SDK標準ファイル名、実際に対応するチップ固有のspl_loader.binパッケージ。

**5.** アップグレード中、RK ツールは loader.bin から idblock.bin を抽出し、複数のバックアップを更新し、維持します。

**6.** idblockパッケージ ddr.bin プリローダー付き。SPL の変種では、Pre Loader は u-boot-spl.bin です。RK SDK は u-boot-spl.bin を定期的にビルドし、対応する rkbin ディレクトリーに rkxxxx_spl_vx.xx.bin として保存します。

**7.** PCのアップグレードツールは、SLC NAND/SPIフラッシュと他のストレージ用の5つのコピーのための2つのIDブロックイメージコピーを維持します。

BOOTROM プロセスを念頭に置いて、次のように「xxx.bin をロードしてxxx関数を実行」を解釈します。 ファームウェアの焼却:

- BOOTROM は DDR を初期化するために ddr.bin を読み込んでいます。
- BOOTROM は usbplug.bin を荷を積み、燃焼のための USB のプラグのファームウェアを使用します。

スタートアップ:

<!-- Chinese baseline PDF p.32 -->

- BOOTROM は DDR を初期化するために ddr.bin を読み込んでいます。
- BOOTROM は、spl.bin をロードして、ローダー機能を実行し、その後のファームウェアをロードします。

一部のチップは、同様の動作と目的のidblockでmcu.binとPCIe.binもパッケージ化します。プリローダーをプリロードします。

SPLの貯蔵の調査順序:

![4.4.2 u-boot spl:元の英語のソース、ページ35](/docs/rockchip-storage-application/assets/en-p035-vector-01.webp)

*4.4.2 u-boot spl: 元の英語のソース、ページ 35*

注:

- SPLはSDカードの起動を有効にすることができます:有効なファームウェアのカードが見つかった場合、その後のファームウェアはそれからSDの起動を完了するためにロードされます。
- 保存先を優先するタグをサポートするSPLファームウェアは、BOOTROMによって検出されたストレージを優先します。 U-Boot開発者ガイドを参照してください。

SPL ストレージ関連のログ:

```text
U-Boot SPL 2017.09-gcc781e0266-230509-dirty #ldq (Nov 24 2023 - 00:15:39)
unknown raw ID 0 0 0
unrecognized JEDEC id bytes: 00, 00, 00
Trying to boot from MMC2
MMC: no card present
mmc_init: -123, time 0
spl: mmc init failed with error: -123
Trying to boot from MMC1                # bootdev 探测结果：MMC2(SD Card)、MMC1(EMMC)、
MTD0(SLC Nand)、MTD1(SPI Nand)、MTD2(SPI Nor)
No misc partition
Trying fit image at 0x4000 sector
```

ブートの流れ:

![4.4.2 u-boot spl:元の英語のソース、ページ36](/docs/rockchip-storage-application/assets/en-p036-vector-01.webp)

*4.4.2 u-boot spl: 元の英語のソース、ページ 36*

> 英語版のソース追加: ページ 36–37 追加のローダープローブ・オーダーとブートフローのペアが SPL テキストの後、後続のローダーセクションで繰り返されます。 中国ソースには、その位置で数字はありません。 それらは、ソースの順番で下に保持する; 配置は、彼らは異なる SPL 専用のフローを記述することを確立していません。

![4.4.2 u-boot spl:元の英語のソース、ページ36](/docs/rockchip-storage-application/assets/en-p036-vector-02.webp)

*4.4.2 u-boot spl: 元の英語のソース、ページ 36*

![4.4.2 u-boot spl:元の英語のソース、ページ 37](/docs/rockchip-storage-application/assets/en-p037-vector-01.webp)

*4.4.2 u-boot spl: 元の英語のソース、ページ 37*

<!-- Chinese baseline PDF p.33 -->

#### 4.4.3 積込み機 {#443-loader}

サポートされているプラットフォームには、RV1107、RV1108、RK3036、RK3128、RK3229などがあります。 このローダーは、一般的に、小型容量ストレージを提供し、U-Bootなしでカーネルを直接起動します。

| チップ | SDカード | ステンレス | EMMC | SPI NOR | SPI NAND |
| --- | --- | --- | --- | --- | --- |
| RV1107/8 | サポートされています | サポートされています | サポートされています | サポートされています | サポートされています |
| RK3036 | サポートされています | 対応可能※1 | 対応可能※1 | サポートされています | サポートされています |
| RK3128 | サポートされています | 対応可能※1 | 対応可能※1 | サポートされています | サポートされています |
| RK3229 | サポートされています | 対応可能※1 | 対応可能※1 | サポートされています | サポートされていません |

※1:RK3036、RK3128、RK3229プロジェクトはSLC NANDやEMMCを使用した場合、小型の小型化装置を直接使用している。

貯蔵の調査順序:

![4.4.3 ローダー:元の英語のソース、ページ 38](/docs/rockchip-storage-application/assets/en-p038-vector-02.webp)

*4.4.3 ローダー: 原発の英語ソース、38ページ*

ブートの流れ:

![4.4.3 ローダー:元の英語のソース、ページ 39](/docs/rockchip-storage-application/assets/en-p039-vector-01.webp)

*4.4.3 ローダー: 原発の英語ソース、39* のページ

<!-- Chinese baseline PDF p.35 -->

## 5. .. パーティションとデータストレージ {#5-partitions-and-data-storage}

### 5.1 データ記憶 {#51-data-storage}

#### 5.1.1 翻訳のアドレス作成入門 {#511-introduction-to-address-translation}

ほとんどのストレージデバイスは、フラットマップされていない:ユーザー論理セクターアドレス(LBA)は、フラッシュ物理部門のアドレス(PBA)に変換されます。 このマッピングは、FTL (フラッシュ翻訳レイヤー)で、摩耗、悪いブロック、およびゴミ収集のアカウントです。 FTLの有無にかかわらず、ユーザーは、論理的なアドレスだけを考慮する必要があります。 ソフトウェアは翻訳を処理します。 セクターアドレス0x4000にアクセスするには、関係は次のとおりです。

![5.1.1 翻訳のアドレス作成入門: 原文の英語ソース、40ページ](/docs/rockchip-storage-application/assets/en-p040-figure-01.webp)

*5.1.1 翻訳のアドレス作成入門: 原文の英語ソース、40ページ*

セクターアドレス 0x4000 へのファイルシステムインターフェイスアクセスのために、アドレス変換は次のようになります。

<!-- Chinese baseline PDF p.36 -->

![5.1.1 翻訳のアドレス作成入門: 原文の英語ソース、ページ41](/docs/rockchip-storage-application/assets/en-p041-figure-01.webp)

*5.1.1 翻訳のアドレス作成入門: 原文の英語ソース、ページ41*

<!-- Chinese baseline PDF p.37 -->

#### 5.1.2 パーティションと論理データアドレス {#512-partitions-and-logical-data-addresses}

![5.1.2 パーティションと論理データアドレス: 元の英語ソース、ページ 42](/docs/rockchip-storage-application/assets/en-p042-figure-01.webp)

*5.1.2 パーティションと論理データアドレス: 元の英語ソース、ページ 42*

### 5.2 パーティションテーブルレイアウト {#52-partition-table-layouts}

RK ストレージ ソリューションには、ストレージ パーティションに保存できる 3 つのパーティションテーブル タイプがあります。: MTD パーティション、GPT および RK パーティション。詳細は Rockchip_Introduction_Partition を参照してください。

| 参加条件 | 説明 | 適当なプラットホーム | 制限事項 |
| --- | --- | --- | --- |
| MTD の仕切り | パラメータで定義し、cmdline を通過しました。uboot-next で起動するサポートはなくなりました。 | すべてのAP※1 | 別のパーティションが必要です |
| GPT | EFI GUID パーティションテーブル。uboot-next でサポート | すべてのAP*2 | リソースをややったほうがよい |
| RK の仕切り | GPT に基づく。主に、リソースを節約するために小型容量ストレージ | RV1107/8, MCU | RK 特異的、ユニバーサルではない |

※1:uboot-next ブランチのプラットフォームは、MTD パーティションをサポートしなくなり、必要に応じて適応が必要です。

<!-- Chinese baseline PDF p.38 -->

※2: uboot-next プラットフォームはデフォルトで GPT を使用します。他のテーブルタイプでは、適応が必要です。

#### 5.2.1 MTDの仕切り {#521-mtd-partition}

Rockchip_Developer_Guide_Linux_Flash_Open_Source_Solution_CN.md を参照してください。

#### 5.2.2 GPTの特長 {#522-gpt}

GPT は、MTD のパーティションに似た構造で、パラメーターファイルによって構成されます。 4 つの違いは次のとおりです。

**1.** 型式をGPTに設定する。

**2.** パラメータのパーティションを定義しない。定義しても使用されていない。

**3.** キーワードを最後のパーティションに追加します。

**4.** ルートフスUIDを指定します。SDKのデフォルトは異なる場合があります。また、DTSで定義された rootfs UUID と一致しなければなりません。

```text
FIRMWARE_VER:8.1
MACHINE_MODEL:RK3326
MACHINE_ID:007
MANUFACTURER: RK3326
MAGIC: 0x5041524B
ATAG: 0x00200800
MACHINE: 3326
CHECK_MASK: 0x80
PWR_HLD: 0,0,A,0,1
TYPE: GPT /* GPT 分区 */
CMDLINE:mtdparts=rk29xxnand:0x00002000@0x00004000 (uboot),0x00002000@0x00006000(trust),0x00002000@0x00008000 (misc),0x00008000@0x0000a000 (resource),0x00010000@0x00012000(kernel),0x00010000@0x00022000 (boot),0x00020000@0x00032000 (recovery),0x00038000@0x00052000(backup),0x00002000@0x0008a000 (security),0x000c0000@0x0008c000(cache),0x00300000@0x0014c000 (system),0x00008000@0x0044c000(metadata),0x000c0000@0x00454000 (vendor),0x00040000@0x00514000 (oem),0x00000400@0x00554000(frp),-@0x00554400 (userdata:grow)
uuid:rootfs=614e0000-0000-4b53-8000-1d28000054a9
```

GPTのアップグレード手順:

**1.** ツールは、パラメータからパーティション定義を読みます。

**2.** 積込み機から保管容量を取得します。

**3.** 最後のパーティションのサイズを変更し、GPTテーブルファイルを作成します。

**4.** 保存先 0 と tail のアドレス -33 で表を書いています。

注1: パラメータファイル自体は保存に書かれていません。

<!-- Chinese baseline PDF p.39 -->

#### 5.2.3 RKの仕切り {#523-rk-partition}

RK パーティションは、GPT のような構造、低リソース使用と高速初期化を備えたカスタムテーブルで、主に RV1107/8 および MCU プラットフォームで使用されます。以下は Linux/Android 製品パーティション定義テンプレートです。

```text
#Flag ⽬前只有两个值，1 为分区需要下载，0 为不需要下载
#type ⽬前有 5 种值，0x1=Vendor 分区 0x2=IDBlock 分区 0x4=Kernel 分区 0x8=boot 分区 0x80000000 = 普通分区

#PartSize 和 PartOffset 字段的值都是以扇区为单位
[System]
FwVersion=16.12.23
# 如果 Nano=1, 则⽣成 nano 的 idblock
Nano=
# 如果 BLANK_GAP＝1, 则⽣成的 idblock 按每 2k 数据间隔 2k 空⽩保存
BLANK_GAP=1
#FILL_BYTE 表⽰分区尾部空⽩⽤什么数据填充，默认为 0
FILL_BYTE=
[IDBlock]
Flag=1
DDR_Bin=rk3399_DDR_800MHz_v1.17.bin
Loader_Bin=rk3399_miniloader_spi_nor_v1.14.bin
PartOffset=0x40
PartSize=0x780
[UserPart1]
Name=trust
Type=0x10
Flag=1
File=trust_1MB.img
PartOffset=0x800
PartSize=0x800
[UserPart2]
Name=uboot
Type=0x20
Flag=1
File=uboot_1MB.img
PartOffset=0x1000
PartSize=0x800
```

正常な仕切り

以下はRTOS製品テンプレートです。現在、Flagのビット[8,10]の仕様は、ソースのRTOS製品のみに適用されます。

```text
#Flag:
#  bits filed:
#  [0]    : skip                  : 0 - disabled (default), 1 - enable
#  [2]    : no partition size     : 0 - diabled (default), 1 - enable
#  [8, 9] : property              : 0 - do not register (default), 1 - read only, 2 - write only, 3 - rw
#  [10]   : register type         : 0 - block partition (default), 1 - MTD partition
#type can suppot 32 partiton types,0x0:undefined 0x1:Vendor 0x2:IDBlock ,bit3:bit31 are available
#PartSize and PartOffset unit by sector
#Gpt_Enable 1:compact gpt,0:normal gpt
#Backup_Partition_Enable 0:no backup,1:backup
#Loader_Encrypt 0:no encrypt,1:rc4
#nano 1:generate idblock in nano format
[System]
FwVersion=1.0
Gpt_Enable=
Backup_Partition_Enable=
Nano=
Loader_Encrypt=
Chip=
Model=
[UserPart1]
Name=IDBlock
Type=0x2
PartOffset=0x80
PartSize=0x80
Flag=
File=../../Image/rk2108_loader.bin,../../Image/Boot2_Fake.bin
[UserPart2]
Name=rtthread
Type=0x8
PartOffset=0x100
PartSize=0xa00
Flag=
File=../../Image/rtthread.img
[UserPart3]
Name=root
Type=
PartOffset=0x1100
PartSize=0x6f00
Flag=0x305
File=../../Image/root.img
```

<!-- Chinese baseline PDF p.40 -->

#### 5.2.4 ENVの仕切り {#524-env-partitions}

ENV(環境変数)は、グローバルデータ管理と転送のためのUボット機構です。ハッシュテーブルはキーのデータエントリとしてユーザーデータを管理します。一部のRKプラットフォームは、ENVパーティションとしてフラッシュでエンブを保存し、cmdlinesからmtdpartsパーティション情報を生成し、ENVテーブルに記録し、SPLまたはU-Bootからカーネルに渡します。

### 5.3 パラメータパーティションテーブル編集ツール {#53-parameter-partition-table-editing-tool}

パーティションテーブルの修正ツールは、パラメータで定義されたパーティションを編集します。パーティションのリサイズは、次のすべてのパーティションのオフセットを調整します。

<!-- Chinese baseline PDF p.41 -->

![5.3 パラメータのパーティションテーブル編集ツール:元の英語ソース、ページ 47](/docs/rockchip-storage-application/assets/en-p047-figure-01.webp)

*5.3 パラメータのパーティションテーブル編集ツール:元の英語ソース、ページ 47*

### 5.4 仕切りは保護を書きます {#54-partition-write-protection}

#### 5.4.1 ブロックデバイスパーティションの保護を記述する {#541-write-protection-for-block-device-partitions}

EMMC と SD CARD は Linux カーネルのデバイスをブロックします。NAND FLASH は、 rknand や rkflash を使用するときにブロックデバイスです。次のコマンドでは、パーティションアクセスプロパティーを設定します。例1: システムパーティションが読み取り専用にします。

```text
./busybox blockdev --setro /dev/block/by-name/system
```

例2:システムが読みやすく、書き込み可能にします。

```text
./busybox blockdev --setrw /dev/block/by-name/system
```

Note: マウントする前にパーティションを設定します。パーティションが書き込み可能で読み書きされたら、ファイルシステムがエラーを報告します。

#### 5.4.2 MTDの仕切りのための保護を書きます {#542-write-protection-for-mtd-partitions}

MTDパーティションは、通常、cmdline で定義されます。 読み専用マークを付けるには、パーティション名に ro を付加します。 特定のパーティションを保護するために、U-Boot がカーネルに cmdline を渡したときに mtdparts を変更します。 例: ブート読み取り専用の設定を行うためにパーティションテーブルを変更します。

<!-- Chinese baseline PDF p.42 -->

```text
mtdparts=rk29xxnand:0x00002000@0x00004000(uboot),0x00004000@0x00006000(boot)ro,...
```

<!-- Chinese baseline PDF p.43 -->

## 6. .. ファームウェアプログラミング {#6-firmware-programming}

プログラミングファームウェアのメインメソッドは、USBアップグレード、SDカードアップグレード、専用のプログラマーによるプログラミングです。

### 6.1 USBのアップグレード {#61-usb-upgrade}

USB アップグレードは、ロックスブとファストブートの 2 つのプロトコルを使用します。このドキュメントは、ロックスブのみを記述します。fastboot については、Rockchip開発者 - ガイド - uboot-nextdev-CN を参照してください。

#### 6.1.1 フロー図 {#611-flow-diagram}

![6.1.1 フロー図:元の英語のソース、ページ49](/docs/rockchip-storage-application/assets/en-p049-vector-01.webp)

*6.1.1 フロー図: 原文の英語ソース、ページ49*

AP のrockusb: マスクロースブ、小型積込み機のrockusbおよびubootのrockusb。 NVM: SPI NOR、SPI NAND、SLC NAND、EMMC、M/TLC NAND。

#### 6.1.2 Windows: RKDevTool {#612-windows-rkdevtool}

GPT/RKPartition レイアウトでは、AP SDK は、完全なファームウェアや個々のパーティションの構成とアップグレードのための開発ツールを提供しています。詳細は、添付ツールのドキュメントを参照してください。 いくつかの便利な機能は、以下に挙げられます。

**1.** デバイスパーティションテーブルを読みます: ローダーアップグレードモードでは、「デバイスパーティションテーブル」をクリックします。

**2.** MSC/MTPモードでは、Loaderモードに入るために「スイッチ」をクリックします。

**3.** アドバンスト機能では、ローダーからマスクロームに切り替える「エンターマスクローム」を使用します。

**4.** ロードまたはマスクモードでは、「デバイスを再起動」を使用します。 ツールインターフェイス:

<!-- Chinese baseline PDF p.44 -->

![6.1.2 Windows: RKDevTool:元の英語のソース、ページ50](/docs/rockchip-storage-application/assets/en-p050-figure-01.webp)

*6.1.2 Windows: RKDevTool:元の英語のソース、ページ50*

高度な機能:

![6.1.2 Windows: RKDevTool:元の英語のソース、ページ50](/docs/rockchip-storage-application/assets/en-p050-figure-02.webp)

*6.1.2 Windows: RKDevTool:元の英語のソース、ページ50*

**1.** マスクロームモードでは、DDRで実行するローダーを選択およびダウンロードします。

**2.** update.imgを解凍して下さい。

**3.** スクリプトを実行します。

**4.** FLASH ID をお読みください。

**5.** FLASH情報を読みます。

**6.** チップ情報を読みます。

**7.** Loader がサポートする拡張機能を読みます。

**8.** デバイスが準備されているかどうかをテストします。

**9.** デバイスを再起動します。

**10.** マスクラムに再起動し、通常はローダーからマスクロームに切り替えます。

<!-- Chinese baseline PDF p.45 -->

**11.** シリアル番号をクリアするためにデータを上書きします。この操作はファームウェアを損傷する可能性があります。

**12.** ロードダヘッダにIDB構造をエクスポートします。

**13.** フィールド16と17から開始アドレスとセクターカウントを使用して消去します。範囲は4 MBに整列する必要があります。それ以外の場合は、意図したよりもデータが消去されることがあります。

**14.** ロードラーのランタイムシリアルポート情報をツール出力ディレクトリにエクスポートします。

**15.** ファームの開始アドレスとフィールド16と17からカウントされたセクターを使用して、ファームウェアイメージをツール出力ディレクトリにエクスポートします。

**16.** 開始セクターを定義します。

**17.** 操作するセクターの数を定義します。

**18.** ツールログ。

#### 6.1.3 Windows: SocToolKit {#613-windows-soctoolkit}

一部のAPは、オープンソースのENVパーティション情報スキームをサポートしています。 パーティションテーブルとブータは、ENVに書かれており、cmdlineを介してカーネルに渡されます。 専用画像パックとアップグレードツールが提供されます。 ツールインターフェイス:

![6.1.3 Windows: SocToolKit:元の英語ソース、ページ51](/assets/localized/figures/en/e01de6ab5e53850621da.webp)

*6.1.3 Windows: SocToolKit:元の英語ソース、ページ51*

#### 6.1.4 Linux: upgrade_tool {#614-linux-upgrade_tool}

Linux ツールは、Android ツールと似た機能を提供します。 ツールインターフェイス:

<!-- Chinese baseline PDF p.46 -->

![6.1.4 Linux: upgrade_tool: 元の英語のソース、ページ52](/docs/rockchip-storage-application/assets/en-p052-figure-01.webp)

※6.1.4 Linux: upgrade_tool: 原発の英語ソース、52*

#### 6.1.5 Linux: SocToolKit の {#615-linux-soctoolkit}

Linux ツールは、Android ツールと似た機能を提供します。

#### 6.1.6 生産ツール {#616-production-tool}

複数のデバイスを非同期プログラミングする生産ツールです。 アップグレード操作が実行されると、各接続デバイスは独立してアップグレードされます。 ツールインターフェイス:

<!-- Chinese baseline PDF p.47 -->

![6.1.6 生産ツール:元の英語ソース、ページ53](/docs/rockchip-storage-application/assets/en-p053-figure-01.webp)

*6.1.6 生産ツール:元の英語ソース、ページ53*

config.iniの各オプションには、詳細なコメントがあります。 共通の構成の選択:

**1.** FW_BURN_EFUSE: 安全なブートを可能にするためにファームウェアをプログラムしている間、ヒューズを書きなさい。 APがOTPかPCBにEFUSEの電源供給制御を使用しなければこれは有効にできません。

**2.** NOTRESET_AFTER_UPGRADE:アップグレード後に再起動しないでください。これは、最初の起動時に電源を失う必要のない製品に必要です。

**3.** FORCE_DATA_BAND:USBパケットサイズを変更します。SPI NOR USB転送が時間外にならないようにしてください。

**4.** SN_DLL_ON:アップグレード中にシリアル番号を記述します。

**5.** RB_CHECK_OFF:ファームウェアのアップグレードが読み戻り検証を必要とするかどうかを制御します。 元の関数は、ここにフラグの極性を定義せずに機能について説明します。

### 6.2 SDカードのアップグレード {#62-sd-card-upgrade}

SD_Firmware_ToolはSDのアップグレード カードにupdate.imgを書きます。 SD/TFスロットに入力し、電源を入れます。SDからデバイスが起動し、回復に入り、内部ストレージをアップグレードします。 ツールインターフェイス:

<!-- Chinese baseline PDF p.48 -->

![6.2 SDカードアップグレード:元の英語ソース、ページ54](/docs/rockchip-storage-application/assets/en-p054-figure-01.webp)

※2 SDカードのアップグレード:オリジナル英語ソース、54ページ*

ツール機能:

**1.** PCBAテスト:アップグレード前にテストを実行します。

**2.** SD ブート:完全なファームウェアを含むブート カードを作成します。

**3.** ディスクを復元: ブートコードを削除し、通常のSDカードの使用のためにカードを回復します。

### 6.3 UARTのアップグレード {#63-uart-upgrade}

UARTは、サポートされているチップのアップグレードをLinux、Windows、および生産ツールで利用できます。

<!-- Chinese baseline PDF p.49 -->

![6.3 UARTのアップグレード:元の英語ソース、ページ55](/assets/localized/figures/en/436fcf823820db23b45b.webp)

*6.3 UARTアップグレード:オリジナル英語ソース、ページ55*

### 6.4 EMMCイメージプログラミング {#64-emmc-image-programming}

SpiImageToolsは、update.imgを専用のプログラマー用の画像に変換します。 ツールインターフェイス:

![6.4 EMMCイメージプログラミング:元の英語のソース、ページ55](/assets/localized/figures/en/6f5fd99cacd62f14b8df.webp)

※6.4 EMMCイメージプログラミング:オリジナル英語ソース、ページ55*

ツール構成:

**1.**空白エリアの記入項目:EMMC の 0x0 を選択します。

**2.** SPI FLASH を選択しないでください。

**3.** データエリアの予約を有効にします。 GPTファームウェアのイメージを作成するには、DSKSIZE をパラメーターに含める必要があります。 Rockchipの生産プログラミング Guide_v1.2を参照してください。 プログラマーの設定:

**1.** EMMCユーザーパーティションにdata.binを書きます。

**2.** RK3188/RKPX3 の場合、EMMC boot1 と boot2 の両方に boot0.bin を書きます。

<!-- Chinese baseline PDF p.50 -->

**3.**プログラマー内の全てのゼロデータをスキップできるようにする。

**4.** デフォルトですべてのCSD値を残します。

**5.** デフォルトでリストされていないEXTCSDエントリを残します。

RK3188/RKPX3:

- EXT_CSD[167] = 0x1f (デバイスでサポートされている場合は、設定してください)。
- EXT_CSD[162] = 0x1:リセットピンを有効にします。
- EXT_CSD[177] = 0x0 (デフォルト)。
- EXT_CSD[178] = 0x0 (デフォルト)。
- EXT_CSD[179] = 0x8: boot1から起動します。

その他のAP:

- EXT_CSD[167] = 0x1f (サポートされている場合は、設定する必要があります)。
- EXT_CSD[162]、EXT_CSD[177]、EXT_CSD[178]、EXT_CSD[179] = 0x0 (デフォルト)。

### 6.5 SLC NANDイメージプログラミング {#65-slc-nand-image-programming}

Rockchip_Developer_Guide_Linux_Nand_Flash_Open_Source_Solution_CN.pdfの対応セクションを参照してください。

### 6.6 SPI NANDイメージプログラミング {#66-spi-nand-image-programming}

Rockchip_Developer_Guide_Linux_Nand_Flash_Open_Source_Solution_CN.pdfの対応セクションを参照してください。

### 6.7 SPI NORイメージプログラミング {#67-spi-nor-image-programming}

Rockchip_Developer_Guide_Linux_Nand_Flash_Open_Source_Solution_CN.pdfの対応セクションを参照してください。

<!-- Chinese baseline PDF p.51 -->

## 7. . ストレージソフトウェアドライバの設定 {#7-storage-software-driver-configuration}

Rockchipは、主に以下のストレージソリューションを提供しています。

| ソリューション | 主な対応デバイスタイプ | サポートされているファイルシステムの主なサポート | プログラミング方法 |
| --- | --- | --- | --- |
| eMMCソリューション | eMMC | オートマチック、EXT、SquashFS | USB のアップグレード、SD カードのアップグレード |
| rknandソリューション | TLC、TLC ナンド | オートマチック、EXT、SquashFS | USB のアップグレード、SD カードのアップグレード |
| rkflashソリューション | SLC ナンド、SPI ナンド | オートマチック、EXT、SquashFS | USB のアップグレード、SD カードのアップグレード |
| rkflashソリューション(SPI NORサポート) | SPI ノル | スカッシュFS、JFFS2 | USB のアップグレード、SD カードのアップグレード、プログラマー |
| SLC ナンドオープンソースソリューション | SLC のナンド | UBIFS | USB のアップグレード、SD カードのアップグレード、プログラマー |
| SPI ナンドオープンソースソリューション | SPI ナンド | UBIFS | USB のアップグレード、SD カードのアップグレード、プログラマー |
| SPI ノルオープンソースソリューション | SPI ノル | スカッシュFS、JFFS2 | USB のアップグレード、SD カードのアップグレード、プログラマー |

### 7.1 u-boot {#71-u-boot}

U-Bootの詳細については、Rockchip開発ガイド - uboot-nextdev-CNのCH05ドライバモジュール/ストレージを参照してください。

### 7.2カーネル {#72-kernel}

カーネル4.4以降では、オープンソースのSPIフラッシュサポートが不完全です。カーネルオープンソースのフラッシュソリューションはU-Bootのものと異なる。

<!-- Chinese baseline PDF p.52 -->

| ソリューション | 主な対応デバイスタイプ | ホスト制御装置ドライバー | Flashフレームワーク | デバイス登録タイプ | サポートされているファイルシステムの主なサポート | プログラミング方法 |
| --- | --- | --- | --- | --- | --- | --- |
| rknandソリューション | MLC TLC のナンド | ドライバー/マンド | ドライバー/マンド | ブロックデバイス | オートマチック、EXT、SquashFS | USB のアップグレード、SD カードのアップグレード |
| rkflashソリューション | SLC ナンド、SPI ナンド | ドライバー/ rkflash | ドライバー/ rkflash | ブロックデバイス | オートマチック、EXT、SquashFS | USB のアップグレード、SD カードのアップグレード |
| rkflashソリューション(SPI NORサポート) | SPI ノル | ドライバー/ rkflash | ドライバー/ rkflash | ブロックまたはMTDデバイス | スカッシュFS、JFFS2 | USB のアップグレード、SD カードのアップグレード、プログラマー |
| SLC ナンドオープンソースソリューション | SLC のナンド | ドライバー/mtd/nand/raw | ドライバー/mtd/nand/raw | mtdの | UBIFS | USB のアップグレード、SD カードのアップグレード、プログラマー |
| SPI ナンドオープンソースソリューション | SPI ナンド | ドライバー/ rkflash | ドライバー/ rkflash | mtdの | UBIFS | USB のアップグレード、SD カードのアップグレード、プログラマー |
| SPI ノルオープンソースソリューション | SPI ノル | ドライバー/ rkflash | ドライバー/ rkflash | MTD または MTD ブロックデバイス | スカッシュFS、JFFS2 | USB のアップグレード、SD カードのアップグレード、プログラマー |

#### 7.2.1 MLC NAND/TLC 否定的: rknand の解決 {#721-mlc-nandtlc-nand-rknand-solution}

構成:

```text
CONFIG_RK_NAND=y
```

ドライバーファイル:

```text
./drivers/rk_nand/
```

<!-- Chinese baseline PDF p.53 -->

#### 7.2.2 SLC NAND/SPI NAND/SPI NOR: rkflash の解決 {#722-slc-nandspi-nandspi-nor-rkflash-solution}

Rockchip_Developer_Guide_Linux_Flash_Open_Source_Solution_CN.md を参照してください。

#### 7.2.3 SLC NAND/SPI NAND/SPI NOR:オープンソースMTDソリューション {#723-slc-nandspi-nandspi-nor-open-source-mtd-solution}

Rockchip_Developer_Guide_Linux_Flash_Open_Source_Solution_CN.md を参照してください。

### 7.3 各段階のストレージのiomux/clk構成とスキャン順序 {#73-storage-iomuxclk-configuration-and-scan-order-at-each-stage}

| ステージ | ストレージデバイス | iomux の設定 | クロック設定 | ドライバー構成 |
| --- | --- | --- | --- | --- |
| マスクローム | スキャン、スピンド、電子、スズカード | 検出されたデバイスのみの構成 | 構成される |  |
| spl の | 優先度1(対応タグ): マスクロームで検出されたデバイス。 優先度2:スキャンも、スピンも、電子マネーも、スズカードもスキャンできます。 | 1. 設定されていない(デフォルト)。 2. . 必要な iommux の設定を補足します。 | ドライバーで構成 | 特定の SDK の dts/defconfig の設定 |
| ユーブート | 優先度1(デフォルトで無効):CONFIG_ROCKCHIP_BOOTDEVで指定されたターゲット。 優先度2(対応タグ): マスクロームで検出されたデバイス。 優先順位 3:スキャンも、スピンも、電子マネー、スカード。 | 設定されていない | ドライバーで構成 | 特定の SDK の dts/defconfig の設定 |
| カーネル | スキャン、スピンド、電子、スズカード |  |  | 特定の SDK の dts/defconfig の設定 |

### 7.4 デュアルストレージ拡張 {#74-dual-storage-extension}

Rockchip_Developer_Guide_Dual_Storage_CN.md を参照してください。

<!-- Chinese baseline PDF p.54 -->

## 8. . オープンソースソリューションのOTA {#8-ota-for-open-source-solutions}

Rockchip_Developer_Guide_Linux_Flash_Open_Source_Solution_CN.md を参照してください。

<!-- Chinese baseline PDF p.55 -->

## 9. . ファイルシステムのサポート {#9-filesystem-support}

### 9.1 UBIFSファイルシステム {#91-ubifs-filesystem}

Rockchip_Developer_Guide_Linux_Flash_Open_Source_Solution_CN.md を参照してください。

### 9.2 JFFS2ファイルシステムのサポート {#92-jffs2-filesystem-support}

Rockchip_Developer_Guide_Linux_Flash_Open_Source_Solution_CN.md を参照してください。

<!-- Chinese baseline PDF p.56 -->

## 日 時 Vendorの貯蔵を使用して {#10-using-vendor-storage}

Vendor Storageはシリアル番号やMACアドレスなどの小さなセキュリティデータを保存します。 参照:

- EMMC: Rockchip_Application_Notes_VendorStorage。
- rkflash: Rockchip_Application_Notes_VendorStorage を使用したフラッシュ。
- MTDを用いたフラッシュ:Rockchip_Developer_Guide_Linux_Flash_Open_Source_Solution_CN.pdf

### 10.1 ベンダーの貯蔵 ID {#101-vendor-storage-id}

Vendor IDは16ビット幅で、その保存場所の独立してデータを識別します。インデックスやファイル名などです。ID 0-31は一般的なSDK機能で予約されています。お客様は32–65535を使用できます。ID関数は以下のとおりです。

<!-- Chinese baseline PDF p.57 -->

| ID | 機能 |
| --- | --- |
| 0 | 予約済み |
| 1 | SN |
| 2 | 無線通信のMAC |
| 3 | 日式 月 |
| 4 | BT MAC(BT MAC) |
| 5 | HDCP 1.4 HDMIの |
| 6 | HDCP 1.4 DPの |
| 7 | hdc 2.xの |
| 8 | DRMキー |
| 9 | プレイレディ・セット |
| 10 | 注意キー |
| 11 | プレイレディ・ロート・キー 0 |
| 12 | プレイレディ・ロート・キー 1 |
| 13 | センサーキャリブレーション |
| 14 | 未来の使い心地を追求するRK |
| 15 | IMEI |
| 16 | LAN_RGMII_DL |
| 17 – 31 | 未来の使い心地を追求するRK |
| 32 - 65535 | ベンダーの使用 |

### 10.2ベンダーストレージAPI {#102-vendor-storage-api}

#### 10.2.1 Uboot API の使い方 {#1021-uboot-api}

```text
int vendor_storage_init (void)
    function: Initialize vendor storage
    input: none
    return: 0, Initialize success
            other, Initialize fail
```

<!-- Chinese baseline PDF p.58 -->

```text
int vendor_storage_read (u32 id, void *pbuf, u32 size)
    function: read vendor storage by id
    input: id, item id; pbuf, data buffer; size, number byte to read.
    return: -1, read fail.
            other: number byte have read.
```

```text
int rk_vendor_write (u32 id, void *pbuf, u32 size)
    function: write vendor storage by id
    input: id, item id; pbuf: data buffer; size: number bytes to write.
    return: 0: write success
            other : write fail
```

#### 10.2.2 カーネル API {#1022-kernel-api}

ソースコード: kernel/drivers/soc/rockchip/rk_vendor_storage.c

ヘッダーを同梱: include/linux/soc/rockchip/rk_vendor_storage.h

```text
int vendor_storage_init (void)
    function: Initialize vendor storage
    input: none
    return:  0, Initialize success
            other, Initialize fail
```

```text
int vendor_storage_read (u32 id, void *pbuf, u32 size)
    function: read vendor storage by id
    input: id, item id; pbuf, data buffer; size, number byte to read.
    return: -1, read fail.
            other: number byte have read.
```

```text
int rk_vendor_write (u32 id, void *pbuf, u32 size)
    function: write vendor storage by id
    input: id, item id; pbuf: data buffer; size: number bytes to write.
    return: 0: write success
            other : write fail
```

#### 10.2.3 ユーザー API {#1023-user-api}

ユーザアプリケーションは、IOCTL を通じて読み書きします。 参照コード:

```text
#include <fcntl.h>
#include <sys/ioctl.h>

#define VENDOR_REQ_TAG  0x56524551
#define VENDOR_READ_IO  _IOW ('v', 0x01, unsigned int)
#define VENDOR_WRITE_IO _IOW ('v', 0x02, unsigned int)
#define VENDOR_SN_ID        1
#define VENDOR_WIFI_MAC_ID  2
#define VENDOR_LAN_MAC_ID   3
#define VENDOR_BLUETOOTH_ID 4

struct rk_vendor_req {
    u32 tag;
    u16 id;
    u16 len;
    u8 data [1];
};

static void print_hex_data (uint8 *s, uint32 *buf, uint32 len)
{
    uint32 i, j, count;

    ERROR ("% s", s);
    for (i = 0; i < len; i += 4)
        ERROR ("% x % x % x % x", buf [i], buf [i + 1], buf [i + 2], buf [i + 3]);
}

int vendor_storage_read_test (void)
{
    u32 i;
    int ret, sys_fd;
    u8 p_buf [2048];/* malloc req buffer or used extern buffer */
    struct rk_vendor_req *req;

    req = (struct rk_vendor_req *) p_buf;
    sys_fd = open ("/dev/vendor_storage", O_RDWR, 0);
    if (sys_fd < 0){
        ERROR ("vendor_storage open fail\n");
        return -1;
    }

    req->tag = VENDOR_REQ_TAG;
    req->id = VENDOR_SN_ID;
    req->len = 512; /* max read length to read*/
    ret = ioctl (sys_fd, VENDOR_READ_IO, req);
    print_hex_data ("vendor read:", (uint32*) req, req->len + 8);
/* return req->len is the real data length stored in the NV-storage */
    if (ret){
        ERROR ("vendor read error\n");
        return -1;
    }

    return 0;
}

int vendor_storage_write_test (void)
{
    uint32 i;
    int ret, sys_fd;
    uint8 p_buf [2048]; /* malloc req buffer or used extern buffer */
    struct rk_vendor_req *req;

    req = (struct rk_vendor_req *) p_buf;
    sys_fd = open ("/dev/vendor_storage", O_RDWR, 0);
    if (sys_fd < 0){
        ERROR ("vendor_storage open fail\n");
        return -1;
    }

    req->tag = VENDOR_REQ_TAG;
    req->id = VENDOR_SN_ID;
    req->len = 32; /* data len */
    for (i = 0; i < 32; i++)
        req->data [i] = i;
    print_hex_data ("vendor write:", (uint32*) req, req->len + 8);
    ret = ioctl (sys_fd, VENDOR_WRITE_IO, req);
    if (ret){
        ERROR ("vendor write error\n");
        return -1;
    }

    return 0;
}
```

<!-- Chinese baseline PDF p.60 -->

#### 10.2.4 PCツールAPI {#1024-pc-tool-api}

PC ツールは、C++ リファレンスプロジェクトにソースコードを 2 つの read/write API で提供します。

```text
int RK_ReadProvisioningData (int id, (PBYTE) pbuf, int size)
    function: read vendor storage by id
    input: id, item id; pbuf, data buffer; size, number byte to read.
    return: 0, read data okay.
            other: read fail.
```

```text
int  RK_WriteProvisioningData (int id, (PBYTE) pbuf, int size)
    function: write vendor storage by id
    input: id, item id; pbuf: data buffer; size: number bytes to write.
    return:  0: write success
            other : write fail
```

### 10.3 使用法のノート {#103-usage-notes}

#### 10.3.1 1つのベンダー項目の最大データサイズ {#1031-maximum-data-size-of-one-vendor-item}

NAND/EMMC ベンダーのパーティションは、64 KB の合計サイズを持っています。NOR は 4 KB を使用します。データは、ベンダー構造に格納されます。

<!-- Chinese baseline PDF p.61 -->

```text
struct vendor_info {
    struct vendor_hdr *hdr; //32byte
    struct vendor_item *item; //8byte * item
    u8 *data; //size = sum (item 1, item 2, ... item n)
    u32 *hash;
    u32 *version2;
};
```

一つの項目だけが書かれている場合:

NAND/EMMC: 単一のデータ項目は 64*1024-32-8-4-4 = 65488 バイトを保持できます。

NOR:単一のデータ項目は4*1024-32-8-4-4 = 4048バイトを保持できます。

#### 10.3.2 VENDORデータに対する二重コピーサポート {#1032-dual-copy-support-for-vendor-data}

デフォルトでは2つのコピーが保存されます。

- コピーを書いても電源が失敗した場合は、古いデータを保持することは無効です。
- コピーを書いている間に電源が失敗した場合、最初のコピーが使用されます。

<!-- Chinese baseline PDF p.62 -->

## 11.11.11 付録の参照 {#11-appendix-references}

参照リンク:

- http://www.linux-mtd.infradead.org/faq/ubi.html
- http://www.linux-mtd.infradead.org/faq/ubifs.html#L_lebsz_mismatch
- http://www.linux-mtd.infradead.org/faq/general.html

{% endraw %}
