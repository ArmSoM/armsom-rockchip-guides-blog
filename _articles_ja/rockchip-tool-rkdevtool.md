---
title: RKDevToolのダウンロードとワークフロー:ローダー、パーティション、update.img
description: RKDevToolは、Rockusbファームウェアの動作のためのWindowsグラフィカルなルートです。 ArmSoM開発ボードを立ち上げたり、特定の書き込み障害を再現したりするときに便利です。
excerpt: RKDevToolは、Rockusbファームウェアの動作のためのWindowsグラフィカルなルートです。 ArmSoM開発ボードを立ち上げたり、特定の書き込み障害を再現したりするときに便利です。
translation_key: rockchip-tool-rkdevtool
slug: rockchip-tool-rkdevtool
lang: ja
date: '2026-11-15'
author: ArmSoM
category: linux
products: []
tags:
- ArmSoM
- Rockchip
- ツール
- RKDevToolの特長
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

![RKDevToolの特長](/assets/rockchip-tools/flows/rkdevtool-en.svg)

## RKDevToolマニュアル:パーティション、ファームウェア、高度な操作 {#rkdevtool-manual-partitions-firmware-and-advanced-operations}

このセクションは、ツール2.88のための2021中国語V1.0マニュアルと2018中国/英語V1.2マニュアルを組み合わせます。 数値化は、 chronological: V1.2 は新しいドキュメントではありません。 パッケージ自体は、3.57リリースノートでスナップショットです。 中国語の数字は、中国オリジナル、マッチング英語の原文から他の言語から来ています。 2021年限定の画面は中国のラベルを保持します。 両エディションの全ての技術機能は以下にカバーされます。

### 1. . 構成の作成、インポート、エクスポート {#1-create-import-and-export-configuration}

#### 1.1 パラメータから構成を作成する {#11-create-configuration-from-parameter}

まず、パラメータが現在のプロジェクトに所属していることを確認します。 空のダウンロード設定領域を右クリックし、インポート設定を選択します。 ツール 2.88 のメニューを表示している次のビューです。

<figure style="margin:1.6rem 0">
<a href="/assets/rockchip-tools/manuals/be6d064c5f70/p02-f01.webp" target="_blank" rel="noopener" aria-label="Open full-size image"><img src="/assets/rockchip-tools/manuals/be6d064c5f70/p02-f01.webp" alt="コンテキストメニューのインポート設定" width="894" height="427" style="width:100%;max-width:894px;height:auto;margin:0 auto"></a>
<figcaption style="margin-top:.6rem;font-size:.9em;line-height:1.55"><strong>図1:コンテキストメニューのインポート構成</strong></figcaption>
</figure>

ファイルダイアログでは、`ParameterFile`を選択し、プロジェクトパラメータファイルを選択します。 ツールは、パーティションテーブルからダウンロードエントリを作成します。

<figure style="margin:1.6rem 0">
<a href="/assets/rockchip-tools/manuals/be6d064c5f70/p02-f02.webp" target="_blank" rel="noopener" aria-label="Open full-size image"><img src="/assets/rockchip-tools/manuals/be6d064c5f70/p02-f02.webp" alt="パーティションの設定を開く前に、パラメータファイルを選択します" width="844" height="673" style="width:100%;max-width:844px;height:auto;margin:0 auto"></a>
<figcaption style="margin-top:.6rem;font-size:.9em;line-height:1.55"><strong>図2: パーティションの設定を開く前に、パラメータファイルを選択します</strong></figcaption>
</figure>

インポート後、未使用のエントリを削除し、残りのエントリに画像を割り当て、ターゲットストレージを選択します。 ストレージ選択は、単一のストレージタイプでオプションです。 バンドルされたデフォルトは、プロジェクトにマッチしない場合があります。 2018 V1.2 の輸入の記入項目は下記の異なったインターフェイスのwordingを使用します。

<figure style="margin:1.6rem 0">
<a href="/assets/rockchip-tools/manuals/6a8a5813c129/p04-f01.webp" target="_blank" rel="noopener" aria-label="Open full-size image"><img src="/assets/rockchip-tools/manuals/6a8a5813c129/p04-f01.webp" alt="V1.2 のパーティション構成インポート" width="835" height="533" style="width:100%;max-width:835px;height:auto;margin:0 auto"></a>
<figcaption style="margin-top:.6rem;font-size:.9em;line-height:1.55"><strong>図3: V1.2のパーティション構成インポート</strong></figcaption>
</figure>

#### 1.2 再使用のための構成を輸出して下さい {#12-export-the-configuration-for-reuse}

設定が完了したら、ダウンロードエリアを右クリックし、`ConfigFile`としてエクスポートします。 次の実行にファイルをインポートします。 V1.2 は、ツールディレクトリの `config.cfg` を置き換えて起動時にこの設定をロードするという記述も行っています。

<figure style="margin:1.6rem 0">
<a href="/assets/rockchip-tools/manuals/6a8a5813c129/p05-f02.webp" target="_blank" rel="noopener" aria-label="Open full-size image"><img src="/assets/rockchip-tools/manuals/6a8a5813c129/p05-f02.webp" alt="現在のパーティション構成をエクスポートする" width="835" height="417" style="width:100%;max-width:835px;height:auto;margin:0 auto"></a>
<figcaption style="margin-top:.6rem;font-size:.9em;line-height:1.55"><strong>図4:現在のパーティションの設定をエクスポートする</strong></figcaption>
</figure>

#### 1.3 起動設定を選択します {#13-choose-the-startup-configuration}

`DEFAULT_IMAGE_CONFIG` を `Config.ini` にセットして、起動時に読み込まれたファイルを選択します。 変更を保存した後にツールを再起動します。 図のパスはソース例で、プロジェクトの設定場所を使用します。

<figure style="margin:1.6rem 0">
<a href="/assets/rockchip-tools/manuals/6a8a5813c129/p05-f01.webp" target="_blank" rel="noopener" aria-label="Open full-size image"><img src="/assets/rockchip-tools/manuals/6a8a5813c129/p05-f01.webp" alt="DEFAULT_IMAGE_CONFIG の Config.ini" width="757" height="524" style="width:100%;max-width:757px;height:auto;margin:0 auto"></a>
<figcaption style="margin-top:.6rem;font-size:.9em;line-height:1.55"><strong>図5:Config.iniのDEFAULT_IMAGE_CONFIG</strong></figcaption>
</figure>

### 2. . ブートダウンロード対負荷ローダプログラミング {#2-boot-download-versus-loader-programming}

#### 2.1 メモリにブートをダウンロード {#21-download-boot-to-memory-only}

ブートダウンロード で マスロム ロードダの DDR 初期化を実行し、デバイスストレージを書き込みせずに usbplug に読み込みます。 最初に読み込むローダーをダブルクリックし、`LoaderToDDR`を選択し、エントリーを確認し、実行します。

<figure style="margin:1.6rem 0">
<a href="/assets/rockchip-tools/manuals/be6d064c5f70/p03-f01.webp" target="_blank" rel="noopener" aria-label="Open full-size image"><img src="/assets/rockchip-tools/manuals/be6d064c5f70/p03-f01.webp" alt="LoaderToDDR は、プログラミングストレージなしで DDR にアップグレードコードを読み込む" width="849" height="639" style="width:100%;max-width:849px;height:auto;margin:0 auto"></a>
<figcaption style="margin-top:.6rem;font-size:.9em;line-height:1.55"><strong>図6: LoaderToDDRは、プログラミングストレージなしでDDRにアップグレードコードを読み込む</strong></figcaption>
</figure>

2018 V1.2 マニュアルは、高度な関数のルートも提供します。 ブートファイルを選択して、[ダウンロード] をクリックします。 同様に、ブートをメモリにロードします。

<figure style="margin:1.6rem 0">
<a href="/assets/rockchip-tools/manuals/6a8a5813c129/p08-f02.webp" target="_blank" rel="noopener" aria-label="Open full-size image"><img src="/assets/rockchip-tools/manuals/6a8a5813c129/p08-f02.webp" alt="V1.2 の高度な機能からブートのダウンロード" width="795" height="251" style="width:100%;max-width:795px;height:auto;margin:0 auto"></a>
<figcaption style="margin-top:.6rem;font-size:.9em;line-height:1.55"><strong>図7: V1.2アドバンスト機能からブートダウンロード</strong></figcaption>
</figure>

V1.2は、ダウンロードリストのドロップダウンで`LoaderToDDR`も提供しています。 どちらのルートも同じ種類のメモリのダウンロードを実行します。 再試行する前に、デバイスを再起動し、DDRはんだ付け、SoC、ローダーの互換性とUSB通信をチェックします。

<figure style="margin:1.6rem 0">
<a href="/assets/rockchip-tools/manuals/6a8a5813c129/p08-f03.webp" target="_blank" rel="noopener" aria-label="Open full-size image"><img src="/assets/rockchip-tools/manuals/6a8a5813c129/p08-f03.webp" alt="LoaderToDDR で V1.2 ダウンロードリスト" width="763" height="479" style="width:100%;max-width:763px;height:auto;margin:0 auto"></a>
<figcaption style="margin-top:.6rem;font-size:.9em;line-height:1.55"><strong>図8: V1.2ダウンロードリストのLoaderToDDR</strong></figcaption>
</figure>

#### 2.2 プログラム 積込み機 永続的に {#22-program-loader-persistently}

永続プログラミングでは、最初の行で`Loader`を選択し、それをチェックして実行します。 マスロムモードとローダーモードの両方が受け入れられ、操作はIDBlockを作成し、ストレージを書き込みます。 DDR、SoC、USBのほかに、フラッシュサポート、はんだ付け、チップフラグを確認します。 断続的な通信障害と、繰り返し故障のデバイス側のためのUSBを検査します。

<figure style="margin:1.6rem 0">
<a href="/assets/rockchip-tools/manuals/be6d064c5f70/p04-f01.webp" target="_blank" rel="noopener" aria-label="Open full-size image"><img src="/assets/rockchip-tools/manuals/be6d064c5f70/p04-f01.webp" alt="Loader は IDBlock を生成し、デバイスストレージを書き込みます" width="894" height="666" style="width:100%;max-width:894px;height:auto;margin:0 auto"></a>
<figcaption style="margin-top:.6rem;font-size:.9em;line-height:1.55"><strong>図9: ローダーは IDBlock を生成し、デバイスストレージを書き込みます</strong></figcaption>
</figure>

### 3. . 仕切りのイメージおよび装置テーブル {#3-partition-images-and-the-device-table}

ローダー/Maskrom に接続し、マセロムのローダーを確認します。 パーティションアドレス/サイズ、画像とストレージの割り当て、パーティションを選択して実行するパラメータを選択します。 アドレスがゼロでないと仮定しない V1.2は、既存のデバイスレイアウトを読み、解析し、読み込むためのデバイスパーティションテーブルを提供しています。 欠損/不用なファイル、大きすぎる画像、USBエラーを別々に解決します。

<figure style="margin:1.6rem 0">
<a href="/assets/rockchip-tools/manuals/be6d064c5f70/p05-f01.webp" target="_blank" rel="noopener" aria-label="Open full-size image"><img src="/assets/rockchip-tools/manuals/be6d064c5f70/p05-f01.webp" alt="パーティション、画像パス、ストレージをチェックした後に選択したエントリを実行します。" width="849" height="638" style="width:100%;max-width:849px;height:auto;margin:0 auto"></a>
<figcaption style="margin-top:.6rem;font-size:.9em;line-height:1.55"><strong>図10: パーティション、画像パス、ストレージをチェックした後に選択したエントリを実行します</strong></figcaption>
</figure>

V1.2 は、各パーティションアドレスをそれぞれ確認する必要があります。 マスク装置のリストを図に示します。 アドレスが正しくロードされていない場合は、ゼロアドレスではなくプロジェクトパラメータファイルを選択します。 デバイスパーティションテーブルを使用して、意図したレイアウトであるときに既存のレイアウトを読み、解析、読み込みます。

<figure style="margin:1.6rem 0">
<a href="/assets/rockchip-tools/manuals/6a8a5813c129/p06-f01.webp" target="_blank" rel="noopener" aria-label="Open full-size image"><img src="/assets/rockchip-tools/manuals/6a8a5813c129/p06-f01.webp" alt="V1.2パーティションのダウンロードリストとデバイスの状態" width="765" height="525" style="width:100%;max-width:765px;height:auto;margin:0 auto"></a>
<figcaption style="margin-top:.6rem;font-size:.9em;line-height:1.55"><strong>図11: V1.2パーティションダウンロードリストとデバイスの状態</strong></figcaption>
</figure>

### 4. . デバイスモードと複数のデバイス {#4-device-modes-and-multiple-devices}

ADB、MSC、MTP、UVC などの検出をした場合は、書き込みする前に Rockusb の loader または Maskrom を入力するためのスイッチを使用します。 数値は、ADBデバイスをその例として使用しています。

<figure style="margin:1.6rem 0">
<a href="/assets/rockchip-tools/manuals/be6d064c5f70/p05-f02.webp" target="_blank" rel="noopener" aria-label="Open full-size image"><img src="/assets/rockchip-tools/manuals/be6d064c5f70/p05-f02.webp" alt="ADBデバイスをRockusbモードに切り替える" width="849" height="643" style="width:100%;max-width:849px;height:auto;margin:0 auto"></a>
<figcaption style="margin-top:.6rem;font-size:.9em;line-height:1.55"><strong>図12: ADBデバイスをRockusbモードに切り替える</strong></figcaption>
</figure>

既にLoaderモードにデバイスがすでにある場合は、Advanced Function で Enter Maskrom を使用します。 スイッチを切った後に表示されるデバイスの状態を再度チェックします。

<figure style="margin:1.6rem 0">
<a href="/assets/rockchip-tools/manuals/be6d064c5f70/p06-f01.webp" target="_blank" rel="noopener" aria-label="Open full-size image"><img src="/assets/rockchip-tools/manuals/be6d064c5f70/p06-f01.webp" alt="ツールのマスクラムを入力します。 2.88" width="849" height="637" style="width:100%;max-width:849px;height:auto;margin:0 auto"></a>
<figcaption style="margin-top:.6rem;font-size:.9em;line-height:1.55"><strong>図13: ツール 2.88 に Maskrom を入力</strong></figcaption>
</figure>

対応する2018 V1.2エントリーは以下に示します。また、ローダーモードのデバイスが必要です。

<figure style="margin:1.6rem 0">
<a href="/assets/rockchip-tools/manuals/6a8a5813c129/p10-f02.webp" target="_blank" rel="noopener" aria-label="Open full-size image"><img src="/assets/rockchip-tools/manuals/6a8a5813c129/p10-f02.webp" alt="V1.2 で loader-to-Maskrom の切り替え" width="775" height="452" style="width:100%;max-width:775px;height:auto;margin:0 auto"></a>
<figcaption style="margin-top:.6rem;font-size:.9em;line-height:1.55"><strong>図14:V1.2でLoader-to-Maskromスイッチング</strong></figcaption>
</figure>

接続されているデバイスを複数台使用し、その後の操作の前にデバイスのドロップダウンでターゲットを選択します。 検出されたデバイスメッセージだけでは意図した書き込みターゲットを識別しません。

<figure style="margin:1.6rem 0">
<a href="/assets/rockchip-tools/manuals/be6d064c5f70/p11-f02.webp" target="_blank" rel="noopener" aria-label="Open full-size image"><img src="/assets/rockchip-tools/manuals/be6d064c5f70/p11-f02.webp" alt="複数のデバイスを接続したときにターゲットを選択します。" width="894" height="675" style="width:100%;max-width:894px;height:auto;margin:0 auto"></a>
<figcaption style="margin-top:.6rem;font-size:.9em;line-height:1.55"><strong>図15: 複数のデバイスが接続されるときにターゲットを選択します</strong></figcaption>
</figure>

### 5. .. update.imgのアップグレードを完了 {#5-complete-updateimg-upgrade}

update.imgを選択し、Somasrom/Loaderに接続し、アップグレードをクリックします。 V1.2 は、このインターフェイスもローダーファイルを受け入れると述べています。 ファイルの可用性、フォーマット/破損、消化器、カプラーのバージョン、パーティションサイズ、チップフラグ、通信をチェックします。 断続的な故障と、繰り返し故障のデバイス側のためのケーブルを点検します。

<figure style="margin:1.6rem 0">
<a href="/assets/rockchip-tools/manuals/be6d064c5f70/p07-f01.webp" target="_blank" rel="noopener" aria-label="Open full-size image"><img src="/assets/rockchip-tools/manuals/be6d064c5f70/p07-f01.webp" alt="update.img を選択し、デバイスモードを確認し、アップグレードを開始します。" width="849" height="636" style="width:100%;max-width:849px;height:auto;margin:0 auto"></a>
<figcaption style="margin-top:.6rem;font-size:.9em;line-height:1.55"><strong>図16:update.imgを選択し、デバイスモードを確認し、アップグレードを開始します。</strong></figcaption>
</figure>

2018 V1.2 アップグレードインターフェースは下記に示します。 つまり、ファームウェアを通じてLoaderファイルも受け付けています。意図した操作が完全なupdate.imgか、またはLoaderのみを使用するかどうかを確認します。

<figure style="margin:1.6rem 0">
<a href="/assets/rockchip-tools/manuals/6a8a5813c129/p07-f01.webp" target="_blank" rel="noopener" aria-label="Open full-size image"><img src="/assets/rockchip-tools/manuals/6a8a5813c129/p07-f01.webp" alt="V1.2 のファームウェア選択とアップグレード制御" width="796" height="633" style="width:100%;max-width:796px;height:auto;margin:0 auto"></a>
<figcaption style="margin-top:.6rem;font-size:.9em;line-height:1.55"><strong>図17:V1.2のファームウェア選択とアップグレード制御</strong></figcaption>
</figure>

### 6. .. アドレスによる強制書き込み {#6-force-writing-by-address}

アドレスで強制書き込みを有効にし、ファイルを選択し、アドレスを入力して実行するエントリを選択します。 通常のパーティションのアドレスを迂回します。実際のレイアウトを検証します。代わりに、誤りや大きすぎの画像を渡します。

<figure style="margin:1.6rem 0">
<a href="/assets/rockchip-tools/manuals/be6d064c5f70/p08-f01.webp" target="_blank" rel="noopener" aria-label="Open full-size image"><img src="/assets/rockchip-tools/manuals/be6d064c5f70/p08-f01.webp" alt="強制アドレスの書き込み、ファイル、アドレス、選択したエントリをチェックする" width="894" height="671" style="width:100%;max-width:894px;height:auto;margin:0 auto"></a>
<figcaption style="margin-top:.6rem;font-size:.9em;line-height:1.55"><strong>図18: 強制アドレスの書き込みについては、ファイル、アドレス、選択したエントリをチェックします。</strong></figcaption>
</figure>

### 7. . 消去ストレージ {#7-erase-storage}

2021マニュアルは、消去前にマスクラムと成功したブートのダウンロードが必要です。 セクター消去は、eMMCのみをリストします。完全な消去は、`emmc|nor|nand`をリストします。 2018マニュアルでは、消去フラッシュはファームウェアの前のシステムブロックを含むすべてのブロックをカバーしています。 アップグレードの失敗を繰り返した後、再試行を予測できますが、データを破壊します。 以前のGUIでは、新しいコマンドラインSPI-erasureサポートが存在していると仮定しないでください。

<figure style="margin:1.6rem 0">
<a href="/assets/rockchip-tools/manuals/be6d064c5f70/p09-f01.webp" target="_blank" rel="noopener" aria-label="Open full-size image"><img src="/assets/rockchip-tools/manuals/be6d064c5f70/p09-f01.webp" alt="セクター消去とフル消去は、異なる制御を使用します" width="894" height="677" style="width:100%;max-width:894px;height:auto;margin:0 auto"></a>
<figcaption style="margin-top:.6rem;font-size:.9em;line-height:1.55"><strong>図19: セクター消去と全消去は異なる制御を使用します</strong></figcaption>
</figure>

### 8. . チップ情報を読む {#8-read-chip-information}

チップ情報を読みます。`Image Chip Flag`は、ローダー/ファームウェアをパッケージするときに使用されるフラグに一致しなければなりません。 不一致では、適切なチップファイルを用意します。

<figure style="margin:1.6rem 0">
<a href="/assets/rockchip-tools/manuals/be6d064c5f70/p09-f02.webp" target="_blank" rel="noopener" aria-label="Open full-size image"><img src="/assets/rockchip-tools/manuals/be6d064c5f70/p09-f02.webp" alt="読み取りチップ出力の画像チップフラグをチェック" width="849" height="403" style="width:100%;max-width:849px;height:auto;margin:0 auto"></a>
<figcaption style="margin-top:.6rem;font-size:.9em;line-height:1.55"><strong>図20: 読み取りチップ出力のイメージチップフラグをチェックする</strong></figcaption>
</figure>

V1.2出力エリアにはチップフラグも表示されます。 チップチェックの失敗については、ファームウェアやローダーパッケージの設定でこの値を比較します。

<figure style="margin:1.6rem 0">
<a href="/assets/rockchip-tools/manuals/6a8a5813c129/p12-f02.webp" target="_blank" rel="noopener" aria-label="Open full-size image"><img src="/assets/rockchip-tools/manuals/6a8a5813c129/p12-f02.webp" alt="V1.2 の破片情報およびイメージの破片の旗の出力" width="834" height="382" style="width:100%;max-width:834px;height:auto;margin:0 auto"></a>
<figcaption style="margin-top:.6rem;font-size:.9em;line-height:1.55"><strong>図21:V1.2で出力されるチップ情報と画像チップフラグ</strong></figcaption>
</figure>

下記のソース包装例はチップフィールドを強調します。 パッケージされたフラグを読み取りアウトに合わせることが示されます。 異なるボードに画像付きチップ値をコピーしないでください。

<figure style="margin:1.6rem 0">
<a href="/assets/rockchip-tools/manuals/6a8a5813c129/p12-f03.webp" target="_blank" rel="noopener" aria-label="Open full-size image"><img src="/assets/rockchip-tools/manuals/6a8a5813c129/p12-f03.webp" alt="パッケージ構成のチップフィールド例" width="836" height="161" style="width:100%;max-width:836px;height:auto;margin:0 auto"></a>
<figcaption style="margin-top:.6rem;font-size:.9em;line-height:1.55"><strong>図22:パッケージ構成におけるチップフィールド例</strong></figcaption>
</figure>

### 9. . 複数のストレージタイプ {#9-multiple-storage-types}

ブートをSomasromでダウンロードし、ストレージリストを読みます。チェックマークは現在のストレージ、クロスはサポートされていないことを意味します。そして、円はサポートされます。 円状のエントリを選択し、ストレージを切り替えます。

<figure style="margin:1.6rem 0">
<a href="/assets/rockchip-tools/manuals/be6d064c5f70/p10-f01.webp" target="_blank" rel="noopener" aria-label="Open full-size image"><img src="/assets/rockchip-tools/manuals/be6d064c5f70/p10-f01.webp" alt="ストレージリストを読んで、サポートされているターゲットに切り替える" width="849" height="634" style="width:100%;max-width:849px;height:auto;margin:0 auto"></a>
<figcaption style="margin-top:.6rem;font-size:.9em;line-height:1.55"><strong>図23: ストレージリストを読み、サポートされているターゲットに切り替える</strong></figcaption>
</figure>

### 日 時 ファームウェアを解凍 {#10-unpack-firmware}

解凍は`output`を使用します:`boot.bin`はパッケージ付きローダーです、`firmware.img`は内部のafptoolファームウェアであり、`Android`は拡大されたfirmware.imgを含んでいます。 ソースファイル名を保持します。

<figure style="margin:1.6rem 0">
<a href="/assets/rockchip-tools/manuals/be6d064c5f70/p11-f01.webp" target="_blank" rel="noopener" aria-label="Open full-size image"><img src="/assets/rockchip-tools/manuals/be6d064c5f70/p11-f01.webp" alt="Unpack を使用して、選択したファームウェアから画像を抽出します" width="894" height="675" style="width:100%;max-width:894px;height:auto;margin:0 auto"></a>
<figcaption style="margin-top:.6rem;font-size:.9em;line-height:1.55"><strong>図24:Unpackを使用して、選択したファームウェアから画像を抽出します</strong></figcaption>
</figure>

V1.2では、Unpackは高度機能にあります。 ファームウェアのコンテンツの検査は出力されます。アンパックはデバイスを自動的にフラッシュしません。

<figure style="margin:1.6rem 0">
<a href="/assets/rockchip-tools/manuals/6a8a5813c129/p08-f01.webp" target="_blank" rel="noopener" aria-label="Open full-size image"><img src="/assets/rockchip-tools/manuals/6a8a5813c129/p08-f01.webp" alt="V1.2 の高度な機能でファームウェアアンパック" width="780" height="246" style="width:100%;max-width:780px;height:auto;margin:0 auto"></a>
<figcaption style="margin-top:.6rem;font-size:.9em;line-height:1.55"><strong>図25:V1.2アドバンスト機能でファームウェアアンパック</strong></figcaption>
</figure>

### 11.11.11 GPTと機能 {#11-gpt-and-capabilities}

V1.2はGPTのための変数か`partition_table.img`を受け入れます。 パラメータを使用するときは、まず、`TYPE:GPT` を含んだことを確認します。

<figure style="margin:1.6rem 0">
<a href="/assets/rockchip-tools/manuals/6a8a5813c129/p09-f01.webp" target="_blank" rel="noopener" aria-label="Open full-size image"><img src="/assets/rockchip-tools/manuals/6a8a5813c129/p09-f01.webp" alt="タイプ:変数のGPT" width="801" height="288" style="width:100%;max-width:801px;height:auto;margin:0 auto"></a>
<figcaption style="margin-top:.6rem;font-size:.9em;line-height:1.55"><strong>図26: パラメータの型:GPT</strong></figcaption>
</figure>

最後のパーティションは、`grow`プロパティーが残りのストレージスペースを受け取る必要があります。 実際のプロジェクトアドレスと名前をコピーするのではなく、例のレイアウトを保持します。

<figure style="margin:1.6rem 0">
<a href="/assets/rockchip-tools/manuals/6a8a5813c129/p09-f02.webp" target="_blank" rel="noopener" aria-label="Open full-size image"><img src="/assets/rockchip-tools/manuals/6a8a5813c129/p09-f02.webp" alt="最後のパーティションのプロパティを成長させる" width="835" height="118" style="width:100%;max-width:835px;height:auto;margin:0 auto"></a>
<figcaption style="margin-top:.6rem;font-size:.9em;line-height:1.55"><strong>図27:最後のパーティションの増殖プロパティ</strong></figcaption>
</figure>

パーティションの説明を確認した後、ダウンロードエリアの対応するパラメータまたはGPTイメージを選択します。 数値はV1.2の選定を示しています。

<figure style="margin:1.6rem 0">
<a href="/assets/rockchip-tools/manuals/6a8a5813c129/p09-f03.webp" target="_blank" rel="noopener" aria-label="Open full-size image"><img src="/assets/rockchip-tools/manuals/6a8a5813c129/p09-f03.webp" alt="ダウンロードエリアのGPTパーティションの説明ファイルを選択します" width="784" height="535" style="width:100%;max-width:784px;height:auto;margin:0 auto"></a>
<figcaption style="margin-top:.6rem;font-size:.9em;line-height:1.55"><strong>図28: ダウンロードエリアのGPTパーティション記述ファイルを選択します</strong></figcaption>
</figure>

ダウンロード前に、`Read Capability` を検査します。 `DirectLBA` は有効にしなければなりません。そうしないと、ツールはサポートされていない GPT を報告します。 アドレスによる強制書き込みは、この要件を削除しません。

<figure style="margin:1.6rem 0">
<a href="/assets/rockchip-tools/manuals/6a8a5813c129/p10-f01.webp" target="_blank" rel="noopener" aria-label="Open full-size image"><img src="/assets/rockchip-tools/manuals/6a8a5813c129/p10-f01.webp" alt="読み出し機能出力におけるDirectLBA の機能" width="835" height="469" style="width:100%;max-width:835px;height:auto;margin:0 auto"></a>
<figcaption style="margin-top:.6rem;font-size:.9em;line-height:1.55"><strong>図29: 読み出し能力出力におけるDirectLBA 機能</strong></figcaption>
</figure>

### 日 時 シリアル番号とトラブルシューティングをクリア {#12-clear-serial-numbers-and-troubleshoot}

#### 12.1 シリアル番号をクリア {#121-clear-serial-numbers}

V1.2 クリアスンは、統一されたライブラリツールによって書かれたシリアル番号を削除します。 英語版マニュアルでは、IDBlock セクター3 で SN/MAC をさらに識別します。どのデバイス情報がクリアされるかを確立します。

<figure style="margin:1.6rem 0">
<a href="/assets/rockchip-tools/manuals/6a8a5813c129/p11-f01.webp" target="_blank" rel="noopener" aria-label="Open full-size image"><img src="/assets/rockchip-tools/manuals/6a8a5813c129/p11-f01.webp" alt="V1.2でSnをクリア" width="787" height="546" style="width:100%;max-width:787px;height:auto;margin:0 auto"></a>
<figcaption style="margin-top:.6rem;font-size:.9em;line-height:1.55"><strong>図30: V1.2でSnをクリア</strong></figcaption>
</figure>

#### 12.2 ダウンロード項目の欠損 {#122-missing-download-item}

未だダウンロード項目については、名前付きパーティションの画像パスを確認してください。 中国語の例はカーネルの名前です。英語の例では、未だブートファイルが報告されています。 実際のエラーメッセージに従って、ファイルを見つけます。

<figure style="margin:1.6rem 0">
<a href="/assets/rockchip-tools/manuals/6a8a5813c129/p11-f02.webp" target="_blank" rel="noopener" aria-label="Open full-size image"><img src="/assets/rockchip-tools/manuals/6a8a5813c129/p11-f02.webp" alt="ダウンロード項目の欠如:メッセージに名前を付けたファイルを調べる" width="459" height="230" style="width:100%;max-width:459px;height:auto;margin:0 auto"></a>
<figcaption style="margin-top:.6rem;font-size:.9em;line-height:1.55"><strong>図31:ダウンロード項目を欠落させる:メッセージに名前を付けたファイルを調べる</strong></figcaption>
</figure>

#### 12.3 ファームウェアの読み込み障害 {#123-firmware-loading-failure}

別のプログラムがファームウェアファイルを保持しているかどうか、その形式が正しいかどうか、破損しているかどうかを確認してください。 チップチェックの失敗のために、チップ情報を読み、Loader/firmware 包装の旗と `Image Chip Flag` を比較します。

<figure style="margin:1.6rem 0">
<a href="/assets/rockchip-tools/manuals/6a8a5813c129/p12-f01.webp" target="_blank" rel="noopener" aria-label="Open full-size image"><img src="/assets/rockchip-tools/manuals/6a8a5813c129/p12-f01.webp" alt="ファームウェアの読み込み失敗メッセージ" width="390" height="236" style="width:100%;max-width:390px;height:auto;margin:0 auto"></a>
<figcaption style="margin-top:.6rem;font-size:.9em;line-height:1.55"><strong>図32: ファームウェアの読み込み失敗メッセージ</strong></figcaption>
</figure>

#### 12.4 ダウンロードまたは検証の失敗 {#124-download-or-verification-failure}

- **ブートのダウンロード障害**:DDRはんだ付け、SoCおよび積込み機の互換性、USBを点検して下さい;再試行の前に再起動して下さい。
- **ファームウェアやパーティションのダウンロードの失敗**:中国マニュアルは、Rockusbとツールを更新することを推奨します。英語版は、ツールとローダーも呼び出します。 シールドケーブルとリアPCポートを試し、フラッシュサポート、はんだ付け、ダメージを検査します。
- **検証失敗**: パラメータのパーティションが自分のイメージを保持できることを確認します。その後、フラッシュマッピングとDDRの安定性を確認します。 ソースは、必要に応じて再試行する前に消去を示唆しています。これは、データの損失を最初に評価する必要があります。

#### 12.5 GPT の書き込みはサポートされていません {#125-gpt-writing-not-supported}

下記のメッセージでは、`Read Capability` を使って `DirectLBA` が有効になっているか確認し、プロジェクト GPT の設定を確認してください。

<figure style="margin:1.6rem 0">
<a href="/assets/rockchip-tools/manuals/6a8a5813c129/p13-f01.webp" target="_blank" rel="noopener" aria-label="Open full-size image"><img src="/assets/rockchip-tools/manuals/6a8a5813c129/p13-f01.webp" alt="GPTがサポートされていない場合は、DirectLBA をチェック" width="834" height="174" style="width:100%;max-width:834px;height:auto;margin:0 auto"></a>
<figcaption style="margin-top:.6rem;font-size:.9em;line-height:1.55"><strong>図33: GPTがサポートされていないときにDirectLBAをチェックする</strong></figcaption>
</figure>

#### 12.6 パス、パーミッション、コンフィギュレーションの変更 {#126-paths-permissions-and-configuration-changes}

中国語以外のシステムで英語のみのツールパスを使用してください。 英語 V1.2 は管理者アカウントが必要です。中国語版は Windows 7/Vista を特異的に名称付けます。 `Config.ini`を変更した後、ツールを再起動します。

### 中国語/英語V1.2の比較 {#additional-chineseenglish-v12-differences}

英語の消去手順は、まず、ファームウェアでupdate.imgまたはloader.binを選択し、Somasrom / Loaderに接続し、EraseFlashをクリックします。 2021中国語マニュアルは明示的にSomasromと事前のブートダウンロードが必要です。 実際のバージョンをフォローしてください。 英語 クリア sn は IDBlock の SN/MAC を指しています。そのため、中国語では統一されたライブラリツールからシリアル番号を記述しています。 ツールとローダーの更新、中国語のアップデート Rockusb とツールの英語版ダウンロード失敗のアドバイスが更新されますので、両方をチェックしてください。 英語は管理者アカウントが必要です。中国語はWin7/Vistaを特記しています。

## 適応性・検証 {#applicability-and-verification}

付属のツールコレクションのドキュメンテーションベースのワークフローです。 ご使用前に基板、SOC、キャリア、SDK/BSP、ホストアーキテクチャを必ず確認します。 フラッシュ、プロビジョニング、書き込みやハードウェアテストの登録は行いません。 あらゆるArmSoM製品に対するサポートは、パッケージの可用性が確立しません。

## GitHubツールディレクトリ、バージョン、SHA-256 {#github-tool-directory-versions-and-sha-256}

マッチング GitHub ディレクトリを開き、必要なホスト/バージョンを選択し、ファイルハッシュを検証し、ディレクトリ全体を抽出します。 リポジトリディレクトリのオープンリンク

[GitHubでツールディレクトリを開きます](https://github.com/ArmSoM/rockchip-tools/tree/main/downloads/rkdevtool)

| プラットフォーム/バージョン | ファイル | SHA-256 |
|---|---|---|
| Windows / 3.37リリースノート | `RKDevTool-windows-directory-snapshot.zip` | `d453bd22c00141f12ef39469629d478aa61304763bdb2977288d6f019a74f20c` |

[GitHub・catalog.json](https://github.com/ArmSoM/rockchip-tools/blob/main/catalog.json)・[SHA256SUMS](https://github.com/ArmSoM/rockchip-tools/blob/main/SHA256SUMS)

## ソース文書と数字 {#source-documents-and-figures}

- RKDevTool_manual_v1.2_cn.pdf
- RKDevTool_manual_v1.2_en.pdf
- 开发工具使用说明_v1.0.pdf


## 関連するワークフローを続行 {#continue-with-the-related-workflow}

- [Rockchipストレージアプリケーションガイド:フラッシュ、ブートフロー、パーティション、プログラミングとベンダーストレージ](/ja/articles/099-rockchip-storage-application/)
- [DriverAssitant 5.13:Windows上でRockusbとADBドライバをインストール](/ja/articles/rockchip-tool-driver-assistant/)
- [upgrade_tool ダウンロード: コマンドラインRockchipファームウェアワークフロー](/ja/articles/rockchip-tool-upgrade-tool/)
- [Rockchipツールのダウンロードとワークフローインデックス](/ja/articles/rockchip-tools-download-guide/)

## 正しいArmSoMボードのドキュメントを見つける {#find-the-correct-armsom-board-documentation}

板およびキャリアの条件のために、プロダクト マニュアルを最初に使用して下さい。 以下は、このアーカイブされたツールがこれらの製品で検証されているという声明ではなく、プラットフォーム参照です。

[ArmSoM Docs](https://docs.armsom.org/)・[Sige7](https://www.armsom.org/sige7)/ [Docs](https://docs.armsom.org/armsom-sige7)・ [CM5](https://www.armsom.org/cm5)/ [Docs](https://docs.armsom.org/armsom-cm5)

{% endraw %}
