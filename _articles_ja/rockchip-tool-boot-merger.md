---
title: boot_merger:DDRとブートコンポーネントを混合することなくRockchipローダーを用意
description: boot_mergerは、初期のコンポーネントをLoaderにパッケージします。 ワークフローでフラッシュするファームウェアが以前所属しています。Loader の生成は、ボード自体が記述されません。
excerpt: boot_mergerは、初期のコンポーネントをLoaderにパッケージします。 ワークフローでフラッシュするファームウェアが以前所属しています。Loader の生成は、ボード自体が記述されません。
translation_key: rockchip-tool-boot-merger
slug: rockchip-tool-boot-merger
lang: ja
date: '2026-11-15'
author: ArmSoM
category: linux
products: []
tags:
- ArmSoM
- Rockchip
- ツール
- boot_merger
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

![boot_merger](/assets/rockchip-tools/flows/boot-merger-en.svg)

`boot_merger`は、初期のコンポーネントをLoaderにパッケージします。 ワークフローでフラッシュするファームウェアが以前所属しています。Loader の生成は、ボード自体が記述されません。 付属のパッケージには、完全なスタンドアローンのユーザーマニュアルではなく、実行可能でリビジョンノートが含まれています。

## 入力は1つのボードSDKから来ます {#inputs-come-from-one-board-sdk}

ローダーは、DDRの初期化、USBダウンロードコンポーネントとブートコードを組み合わせる場合があります。 正式`rkbin`リポジトリのRockchipのRK3588構成は、`[CODE471_OPTION]`、`[CODE472_OPTION]`、`[LOADER_OPTION]`および`[OUTPUT]`を記述します。 `FlashData`と`FlashBoot`は異なるコンポーネントにポイントします。 ファイル名に同じ SoC が含まれているため、ボード SDK で供給された設定を単独で組み立てるのではなく保存します。

## 制御された包装のプロシージャ {#a-controlled-packaging-procedure}

1. ボードのリビジョン、メモリタイプ、容量、SoC、および意図したストレージを識別します。 作業用ローダーを保存して、変更する前に、何も保存します。
2. SDK のロード・コンフィギュレーション全体と参照されたバイナリを独立したビルド・ディレクトリにコピーします。 想定した作業ディレクトリから相対パスを解決します。
3. ホストパッケージとSDK-documentedインボケーションを選択します。 収集のLinuxノートは1.45に達します。 macOSは1.3とWindows 1.32をラベル付けされています。 同期リリースセットではありません。
4. 出力パス、ファイルサイズ、ハッシュ、および返送ステータスを確認します。 入力設定と、結果とともに入力されたバイナリバージョンをすべて保持します。
5. 文書化された手順を使用して、回復可能な開発ボードで検証します。 IDBlock を記述するメモリをダウンロードし、保存します。

## なぜバージョンの詳細が問題なのか {#why-version-details-matter}

Linux ノートでは、IDBlock のアライメントの変更、2K インターレーブと CRC 関連のオプションについて説明します。 これらはファイル名だけでなく、ブート形式に影響を与えます。 フォーマットフラグを別のBSPに持ち込まないでください。対応するブートROM/ローダーの要件を確認せずに。

## 失敗のトリアージ {#failure-triage}

ファイルの欠損は、パス/設定の問題を示します。 メモリ固有の入力をチェックするためのDDR初期化コールに失敗する生成されたファイル。 成功したパッケージング出口は、ローダーがターゲットを初期化できることを証明しません。 既知の作業用ローダーと回復ルートを保持します。 この記事では、準備と検証ワークフローを提供します。 コマンドは、付属のマニュアルから不在に渡っていません。

## 適応性・検証 {#applicability-and-verification}

付属のツールコレクションのドキュメンテーションベースのワークフローです。 ご使用前に基板、SOC、キャリア、SDK/BSP、ホストアーキテクチャを必ず確認します。 フラッシュ、プロビジョニング、書き込みやハードウェアテストの登録は行いません。 あらゆるArmSoM製品に対するサポートは、パッケージの可用性が確立しません。

## GitHubツールディレクトリ、バージョン、SHA-256 {#github-tool-directory-versions-and-sha-256}

マッチング GitHub ディレクトリを開き、必要なホスト/バージョンを選択し、ファイルハッシュを検証し、ディレクトリ全体を抽出します。 リポジトリディレクトリのオープンリンク

[GitHubでツールディレクトリを開きます](https://github.com/ArmSoM/rockchip-tools/tree/main/downloads/boot-merger)

| プラットフォーム/バージョン | ファイル | SHA-256 |
|---|---|---|
| Linux/1.45リリースノート | `boot_merger-linux-directory-snapshot.zip` | `185fb0b12c95317f70a683919f36486153e7219a60c30bd3c9ef0a5019783bbb` |
| macOS / 1.3 | `boot_merger_v1.3_mac.zip` | `c9427f5e6448c610dae2e450ad1e245d03c39fd36756bbb02b78f20a0228f64f` |
| ウィンドウズ/ 1.32 | `boot_merger_v1.32.zip` | `00e12d8683c73c62df0d10102d284407721ab90310d10da23e8e090cdac124f9` |

[GitHub・catalog.json](https://github.com/ArmSoM/rockchip-tools/blob/main/catalog.json)・[SHA256SUMS](https://github.com/ArmSoM/rockchip-tools/blob/main/SHA256SUMS)

## ソース文書と数字 {#source-documents-and-figures}

- boot_merger Linux revison.log を 1.35 で; macOS 1.3 と Windows 1.32 パッケージノート
- [https://github.com/rockchip-linux/rkbin/blob/master/RKBOOT/RK3588MINIALL.ini](https://github.com/rockchip-linux/rkbin/blob/master/RKBOOT/RK3588MINIALL.ini)

## 関連するワークフローを続行 {#continue-with-the-related-workflow}

- [rk_ddrbin_tool: DDR初期化パラメータの検査と変更](/ja/articles/rockchip-tool-ddrbin-tool/)
- [RKDevToolのダウンロードとワークフロー:ローダー、パーティション、update.img](/ja/articles/rockchip-tool-rkdevtool/)
- [afptool と rkImageMaker: Rockchip update.img を理解してパッケージ化](/ja/articles/rockchip-tool-firmware-pack-tools/)
- [Rockchipツールのダウンロードとワークフローインデックス](/ja/articles/rockchip-tools-download-guide/)

## 正しいArmSoMボードのドキュメントを見つける {#find-the-correct-armsom-board-documentation}

板およびキャリアの条件のために、プロダクト マニュアルを最初に使用して下さい。 以下は、このアーカイブされたツールがこれらの製品で検証されているという声明ではなく、プラットフォーム参照です。

[ArmSoM Docs](https://docs.armsom.org/)・[Sige7](https://www.armsom.org/sige7)/ [Docs](https://docs.armsom.org/armsom-sige7)・ [CM5](https://www.armsom.org/cm5)/ [Docs](https://docs.armsom.org/armsom-cm5)

{% endraw %}
