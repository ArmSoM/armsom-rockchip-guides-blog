---
title: 'PinDebug: RockchipIOMUX、GPIOおよび電圧ドメインを点検して下さい'
description: PinDebug は、現在設定されているレジスタとピン機能の計画をターゲットに繋げます。 GPIOや周辺機器にパッドが割り当てられているため、インターフェイスが失敗すると便利です。
excerpt: PinDebug は、現在設定されているレジスタとピン機能の計画をターゲットに繋げます。 GPIOや周辺機器にパッドが割り当てられているため、インターフェイスが失敗すると便利です。
translation_key: rockchip-tool-pin-debug
slug: rockchip-tool-pin-debug
lang: ja
date: '2026-11-15'
author: ArmSoM
category: interfaces
products: []
tags:
- ArmSoM
- Rockchip
- ツール
- ピンデバグ
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

![ピンデバグ](/assets/rockchip-tools/flows/pin-debug-en.svg)

## 完全なPinDebug V1.1ワークフロー {#complete-pindebug-v11-workflow}

マニュアルリストRK3588、RK3566、RK3568、RV1126、RV1109、RV1106、RV1103およびRK3528。 PinDebug の問い合わせ IOMUX および構成ピン特性; 供給された Windows 1.18 および Linux 1.11 インターフェイスは異なってもよいです。 下記のカバーソースセクション1.1–1.11;イラストは元の中国インターフェイスを保持します。

### 1.1 プロジェクトを開く {#11-open-a-project}

操作の前に SoC を選択します。 ピンページは、ピン/GPIO: 関数で検索し、設定コマンドをプリントする機能を右クリックするか、接続されたときにダブルクリックして直接適用します。 ピンとIO-numberのカラムはソート可能です。 モジュールによるIOmuxページグループ制御可能な信号。

<figure style="margin:1.6rem 0">
<a href="/assets/rockchip-tools/manuals/1cae2e2c0777/p02-f01.webp" target="_blank" rel="noopener" aria-label="View full-size image"><img src="/assets/rockchip-tools/manuals/1cae2e2c0777/p02-f01.webp" alt="チップを選択し、プロジェクトを開きます" width="551" height="242" style="width:100%;max-width:551px;height:auto;margin:0 auto"></a>
<figcaption style="margin-top:.6rem;font-size:.9em;line-height:1.55"><strong>図1:チップを選択し、プロジェクトを開く</strong></figcaption>
</figure>

<figure style="margin:1.6rem 0">
<a href="/assets/rockchip-tools/manuals/1cae2e2c0777/p02-f02.webp" target="_blank" rel="noopener" aria-label="View full-size image"><img src="/assets/rockchip-tools/manuals/1cae2e2c0777/p02-f02.webp" alt="ピンとピンビューの代替機能" width="1026" height="380" style="width:100%;max-width:1026px;height:auto;margin:0 auto"></a>
<figcaption style="margin-top:.6rem;font-size:.9em;line-height:1.55"><strong>図2:ピンとピンビューの代替関数</strong></figcaption>
</figure>

<figure style="margin:1.6rem 0">
<a href="/assets/rockchip-tools/manuals/1cae2e2c0777/p03-f01.webp" target="_blank" rel="noopener" aria-label="View full-size image"><img src="/assets/rockchip-tools/manuals/1cae2e2c0777/p03-f01.webp" alt="IOmux を機能モジュールでブラウズする" width="1026" height="425" style="width:100%;max-width:1026px;height:auto;margin:0 auto"></a>
<figcaption style="margin-top:.6rem;font-size:.9em;line-height:1.55"><strong>図3: IOmux を機能モジュールでブラウズする</strong></figcaption>
</figure>

### 1.2 デバイスを接続する {#12-connect-the-device}

ADB 通信は、ADB を利用しています。 プロジェクトを開き、デバイス上で ADB を有効にし、ホストを接続してツールバー接続アイコンをクリックします。

<figure style="margin:1.6rem 0">
<a href="/assets/rockchip-tools/manuals/1cae2e2c0777/p03-f02.webp" target="_blank" rel="noopener" aria-label="View full-size image"><img src="/assets/rockchip-tools/manuals/1cae2e2c0777/p03-f02.webp" alt="デバイスを接続する" width="738" height="152" style="width:100%;max-width:738px;height:auto;margin:0 auto"></a>
<figcaption style="margin-top:.6rem;font-size:.9em;line-height:1.55"><strong>図4:デバイスを接続する</strong></figcaption>
</figure>

### 1.3 読む IOMUX {#13-read-iomux}

すべての IOMUX レジスタを読んで、Pin と IOmux の両方のページを更新します。 オフライン定義は、実際のデバイスの読み込みバックを置き換えません。

<figure style="margin:1.6rem 0">
<a href="/assets/rockchip-tools/manuals/1cae2e2c0777/p03-f03.webp" target="_blank" rel="noopener" aria-label="View full-size image"><img src="/assets/rockchip-tools/manuals/1cae2e2c0777/p03-f03.webp" alt="デバイスからIOMUXを読みます" width="879" height="149" style="width:100%;max-width:879px;height:auto;margin:0 auto"></a>
<figcaption style="margin-top:.6rem;font-size:.9em;line-height:1.55"><strong>図5:デバイスからIOMUXを読み込む</strong></figcaption>
</figure>

<figure style="margin:1.6rem 0">
<a href="/assets/rockchip-tools/manuals/1cae2e2c0777/p04-f01.webp" target="_blank" rel="noopener" aria-label="View full-size image"><img src="/assets/rockchip-tools/manuals/1cae2e2c0777/p04-f01.webp" alt="IOmuxビューの現在の関数" width="1026" height="606" style="width:100%;max-width:1026px;height:auto;margin:0 auto"></a>
<figcaption style="margin-top:.6rem;font-size:.9em;line-height:1.55"><strong>図6:IOmuxビューの現在の関数</strong></figcaption>
</figure>

<figure style="margin:1.6rem 0">
<a href="/assets/rockchip-tools/manuals/1cae2e2c0777/p04-f02.webp" target="_blank" rel="noopener" aria-label="View full-size image"><img src="/assets/rockchip-tools/manuals/1cae2e2c0777/p04-f02.webp" alt="Pinビューで強調表示された有効関数" width="1026" height="516" style="width:100%;max-width:1026px;height:auto;margin:0 auto"></a>
<figcaption style="margin-top:.6rem;font-size:.9em;line-height:1.55"><strong>図7:ピンビューで強調表示された機能を有効にしました</strong></figcaption>
</figure>

### 1.4 IOMUX の変更 {#14-modify-iomux}

IOmux の機能IO をチェックすると、その機能が選択されます。GPIO を選択するとクリアになります。 競合プロンプトでは、キャンセルまたは確認ができます。

<figure style="margin:1.6rem 0">
<a href="/assets/rockchip-tools/manuals/1cae2e2c0777/p05-f01.webp" target="_blank" rel="noopener" aria-label="View full-size image"><img src="/assets/rockchip-tools/manuals/1cae2e2c0777/p05-f01.webp" alt="外部機能の衝突プロンプト" width="554" height="249" style="width:100%;max-width:554px;height:auto;margin:0 auto"></a>
<figcaption style="margin-top:.6rem;font-size:.9em;line-height:1.55"><strong>図8: 代替機能の衝突プロンプト</strong></figcaption>
</figure>

### 1.5 プルとドライブの設定 {#15-pull-and-drive-settings}

有効機能のIOと右クリックを選択して、プル構成とドライブ強度を読み、または変更します。 元の図は、EMMC_CLKOUT を使用します。 変更前に、ストレージコントローラが積極的に使用しているかどうかを確認してください。

<figure style="margin:1.6rem 0">
<a href="/assets/rockchip-tools/manuals/1cae2e2c0777/p05-f02.webp" target="_blank" rel="noopener" aria-label="View full-size image"><img src="/assets/rockchip-tools/manuals/1cae2e2c0777/p05-f02.webp" alt="EMMC_CLKOUTの引きおよびドライブ強さを点検して下さい" width="897" height="276" style="width:100%;max-width:897px;height:auto;margin:0 auto"></a>
<figcaption style="margin-top:.6rem;font-size:.9em;line-height:1.55"><strong>図9:EMMC_CLKOUTの引きおよびドライブ強さを点検して下さい</strong></figcaption>
</figure>

<figure style="margin:1.6rem 0">
<a href="/assets/rockchip-tools/manuals/1cae2e2c0777/p05-f03.webp" target="_blank" rel="noopener" aria-label="View full-size image"><img src="/assets/rockchip-tools/manuals/1cae2e2c0777/p05-f03.webp" alt="EMMC_CLKOUT プロパティの設定" width="557" height="271" style="width:100%;max-width:557px;height:auto;margin:0 auto"></a>
<figcaption style="margin-top:.6rem;font-size:.9em;line-height:1.55"><strong>図10: EMMC_CLKOUT プロパティの設定</strong></figcaption>
</figure>

### 1.6 GPIOデータの読み込みと変更 {#16-read-and-modify-gpio-data}

ソースはGPIO1C3を使用します。 GPIO機能チェックボックスはGPIOモードを示します。 方向はGPIO `ddr`、出力レベルは`dr`、PMU `vsel`、および`ext_port`からのポートレベルから来ます。 ここでは、DDRメモリではなく、`ddr`は方向レジスタです。

<figure style="margin:1.6rem 0">
<a href="/assets/rockchip-tools/manuals/1cae2e2c0777/p06-f01.webp" target="_blank" rel="noopener" aria-label="View full-size image"><img src="/assets/rockchip-tools/manuals/1cae2e2c0777/p06-f01.webp" alt="GPIOステータスとシグナルレベル" width="1026" height="315" style="width:100%;max-width:1026px;height:auto;margin:0 auto"></a>
<figcaption style="margin-top:.6rem;font-size:.9em;line-height:1.55"><strong>図11:GPIOステータスとシグナルレベル</strong></figcaption>
</figure>

<figure style="margin:1.6rem 0">
<a href="/assets/rockchip-tools/manuals/1cae2e2c0777/p06-f02.webp" target="_blank" rel="noopener" aria-label="View full-size image"><img src="/assets/rockchip-tools/manuals/1cae2e2c0777/p06-f02.webp" alt="GPIO1C3 プロパティの設定" width="533" height="401" style="width:100%;max-width:533px;height:auto;margin:0 auto"></a>
<figcaption style="margin-top:.6rem;font-size:.9em;line-height:1.55"><strong>図12: GPIO1C3 プロパティの設定</strong></figcaption>
</figure>

### 1.7 読み取りレギュレータ {#17-read-regulators}

ツールは、`cat` でデバイスレギュレータ・サマリー・ノードを読み、すべてのドメインを解析します。 マニュアルは、完全なノードパスを指定しません。

<figure style="margin:1.6rem 0">
<a href="/assets/rockchip-tools/manuals/1cae2e2c0777/p06-f03.webp" target="_blank" rel="noopener" aria-label="View full-size image"><img src="/assets/rockchip-tools/manuals/1cae2e2c0777/p06-f03.webp" alt="規制情報を読む" width="1026" height="292" style="width:100%;max-width:1026px;height:auto;margin:0 auto"></a>
<figcaption style="margin-top:.6rem;font-size:.9em;line-height:1.55"><strong>図13: 規制情報を読む</strong></figcaption>
</figure>

<figure style="margin:1.6rem 0">
<a href="/assets/rockchip-tools/manuals/1cae2e2c0777/p07-f01.webp" target="_blank" rel="noopener" aria-label="View full-size image"><img src="/assets/rockchip-tools/manuals/1cae2e2c0777/p07-f01.webp" alt="規制当局およびパワードメイン情報" width="1026" height="413" style="width:100%;max-width:1026px;height:auto;margin:0 auto"></a>
<figcaption style="margin-top:.6rem;font-size:.9em;line-height:1.55"><strong>図14: 規制者およびパワードメイン情報</strong></figcaption>
</figure>

### 1.8 読みます 電圧ドメイン選択 {#18-read-voltage-domain-selection}

ツールは、電圧選択レジスタをドメインリストに解析します。 セクション1.8は、`vesl`を綴り、1.6は`vsel`と言います。このソースの矛盾は保持されます。 選択値は測定電圧ではありません。

<figure style="margin:1.6rem 0">
<a href="/assets/rockchip-tools/manuals/1cae2e2c0777/p07-f02.webp" target="_blank" rel="noopener" aria-label="View full-size image"><img src="/assets/rockchip-tools/manuals/1cae2e2c0777/p07-f02.webp" alt="電圧ドメイン選択をお読みください" width="566" height="160" style="width:100%;max-width:566px;height:auto;margin:0 auto"></a>
<figcaption style="margin-top:.6rem;font-size:.9em;line-height:1.55"><strong>図15: 電圧ドメイン選択を読み取ります</strong></figcaption>
</figure>

<figure style="margin:1.6rem 0">
<a href="/assets/rockchip-tools/manuals/1cae2e2c0777/p07-f03.webp" target="_blank" rel="noopener" aria-label="View full-size image"><img src="/assets/rockchip-tools/manuals/1cae2e2c0777/p07-f03.webp" alt="パワードメインVsel値" width="252" height="340" style="width:100%;max-width:252px;height:auto;margin:0 auto"></a>
<figcaption style="margin-top:.6rem;font-size:.9em;line-height:1.55"><strong>図16:パワードメインVsel値</strong></figcaption>
</figure>

### 1.9 IOmux をチェックする {#19-check-iomux}

モジュールによって選択したIOを出力し、モジュールが複数のモードを提供するときにどのIOセットがアクティブであるかを判断します。

<figure style="margin:1.6rem 0">
<a href="/assets/rockchip-tools/manuals/1cae2e2c0777/p07-f04.webp" target="_blank" rel="noopener" aria-label="View full-size image"><img src="/assets/rockchip-tools/manuals/1cae2e2c0777/p07-f04.webp" alt="IOmux の設定をチェックする" width="635" height="136" style="width:100%;max-width:635px;height:auto;margin:0 auto"></a>
<figcaption style="margin-top:.6rem;font-size:.9em;line-height:1.55"><strong>図17:IOmuxの設定をチェックする</strong></figcaption>
</figure>

<figure style="margin:1.6rem 0">
<a href="/assets/rockchip-tools/manuals/1cae2e2c0777/p08-f01.webp" target="_blank" rel="noopener" aria-label="View full-size image"><img src="/assets/rockchip-tools/manuals/1cae2e2c0777/p08-f01.webp" alt="モジュールによるIOmuxモードチェック結果" width="1026" height="503" style="width:100%;max-width:1026px;height:auto;margin:0 auto"></a>
<figcaption style="margin-top:.6rem;font-size:.9em;line-height:1.55"><strong>図18: IOmuxモードはモジュールによって結果を確認します</strong></figcaption>
</figure>

### 1.10 GPIO のエクスポート構成 {#110-export-gpio-configuration}

プロジェクトを開封した後、GPIO設定をExcelテーブルにエクスポートします。 選択した SoC を録音し、デバイス読み取り値から静的定義を区別します。

<figure style="margin:1.6rem 0">
<a href="/assets/rockchip-tools/manuals/1cae2e2c0777/p08-f02.webp" target="_blank" rel="noopener" aria-label="View full-size image"><img src="/assets/rockchip-tools/manuals/1cae2e2c0777/p08-f02.webp" alt="GPIO 設定テーブルのエクスポート" width="1026" height="571" style="width:100%;max-width:1026px;height:auto;margin:0 auto"></a>
<figcaption style="margin-top:.6rem;font-size:.9em;line-height:1.55"><strong>図19:GPIO設定表のエクスポート</strong></figcaption>
</figure>

### 1.11 オフライン GPIO コマンドのルックアップ {#111-offline-gpio-command-lookup}

プロジェクトが開いていると、デバイスを接続することなく、IOMUX、プル、ドライブ強度、Schmitt-triggerコマンドを調べます。 構文用の`help`を入力します。マニュアルは`gpio0a0`を示しています。 生成されたコマンドは、キャリア配線の適合性を確立しません。

<figure style="margin:1.6rem 0">
<a href="/assets/rockchip-tools/manuals/1cae2e2c0777/p09-f01.webp" target="_blank" rel="noopener" aria-label="View full-size image"><img src="/assets/rockchip-tools/manuals/1cae2e2c0777/p09-f01.webp" alt="オフライン GPIO コマンドヘルプ" width="1026" height="243" style="width:100%;max-width:1026px;height:auto;margin:0 auto"></a>
<figcaption style="margin-top:.6rem;font-size:.9em;line-height:1.55"><strong>図20:オフラインGPIOコマンドヘルプ</strong></figcaption>
</figure>

<figure style="margin:1.6rem 0">
<a href="/assets/rockchip-tools/manuals/1cae2e2c0777/p09-f02.webp" target="_blank" rel="noopener" aria-label="View full-size image"><img src="/assets/rockchip-tools/manuals/1cae2e2c0777/p09-f02.webp" alt="GPIO のレジスタコマンドを調べる" width="1026" height="211" style="width:100%;max-width:1026px;height:auto;margin:0 auto"></a>
<figcaption style="margin-top:.6rem;font-size:.9em;line-height:1.55"><strong>図21: GPIOのレジスタコマンドを調べる</strong></figcaption>
</figure>

### オフラインの検索構文はスクリーンショットから渡します {#offline-lookup-syntax-transcribed-from-the-screenshot}

シェルではなく、ツール検索ボックスにこれらを入力します。 正規表現がサポートされています。 スクリーンショットをエクスポートして検索すると、プロジェクトが異なるため、レジスタアドレスが異なるため、それらを単一のボード構成に結合しないでください。

```text
gpio [mux|pull|ds|smt|ddr|dr]
gpio0a0
gpio0a0 mux
gpio0a0 pull
gpio0a0 ds
gpio0a0 smt
gpio0a0 ddr
gpio0a0 dr
gpio0a0 ddr|dr
```

## 適応性・検証 {#applicability-and-verification}

付属のツールコレクションのドキュメンテーションベースのワークフローです。 ご使用前に基板、SOC、キャリア、SDK/BSP、ホストアーキテクチャを必ず確認します。 フラッシュ、プロビジョニング、書き込みやハードウェアテストの登録は行いません。 あらゆるArmSoM製品に対するサポートは、パッケージの可用性が確立しません。

## GitHubツールディレクトリ、バージョン、SHA-256 {#github-tool-directory-versions-and-sha-256}

マッチング GitHub ディレクトリを開き、必要なホスト/バージョンを選択し、ファイルハッシュを検証し、ディレクトリ全体を抽出します。 リポジトリディレクトリのオープンリンク

[GitHubでツールディレクトリを開きます](https://github.com/ArmSoM/rockchip-tools/tree/main/downloads/pin-debug)

| プラットフォーム/バージョン | ファイル | SHA-256 |
|---|---|---|
| Linux/1.21 の | `pin_debug_tool_v1.11_for_linux.tar.gz` | `16cb25b8fc2533e8f730a790c7486ab5042baa964b3bdb95a161ddce143c4a34` |
| ウィンドウズ/ 1.18 | `pin_debug_tool_v1.18_20250322_win.zip` | `88c550ee9a578eaa451a9b8a05b3d088247dc63dd9bd426b832191994dc6a7d5` |

[GitHub・catalog.json](https://github.com/ArmSoM/rockchip-tools/blob/main/catalog.json)・[SHA256SUMS](https://github.com/ArmSoM/rockchip-tools/blob/main/SHA256SUMS)

## ソース文書と数字 {#source-documents-and-figures}

- PinDebug_UserManual.pdf

## 関連するワークフローを続行 {#continue-with-the-related-workflow}

- [RockchipLinux Pinctrl:GPIO、IMUX、ドライブ強度とDTSガイド](/ja/articles/116-rockchip-linux-pinctrl/)
- [USB SQツール1.5:USB 眼科診断から PHY 設定](/ja/articles/rockchip-tool-usb-sq-tool/)
- [Rockchipツールのダウンロードとワークフローインデックス](/ja/articles/rockchip-tools-download-guide/)

## 正しいArmSoMボードのドキュメントを見つける {#find-the-correct-armsom-board-documentation}

板およびキャリアの条件のために、プロダクト マニュアルを最初に使用して下さい。 以下は、このアーカイブされたツールがこれらの製品で検証されているという声明ではなく、プラットフォーム参照です。

[ArmSoM Docs](https://docs.armsom.org/)・[Sige7](https://www.armsom.org/sige7)/ [Docs](https://docs.armsom.org/armsom-sige7)・ [CM5](https://www.armsom.org/cm5)/ [Docs](https://docs.armsom.org/armsom-cm5)

{% endraw %}
