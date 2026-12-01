---
title: 'rk_ddrbin_tool: DDR初期化パラメータの検査と変更'
description: DDRバイナリは、Linuxが起動する前に、初期メモリの初期化を制御します。 rk_ddrbin_tool は、サポートされている DDR バイナリ内でサポートされているパラメーターを変更します。
excerpt: DDRバイナリは、Linuxが起動する前に、初期メモリの初期化を制御します。 rk_ddrbin_tool は、サポートされている DDR バイナリ内でサポートされているパラメーターを変更します。
translation_key: rockchip-tool-ddrbin-tool
slug: rockchip-tool-ddrbin-tool
lang: ja
date: '2026-11-15'
author: ArmSoM
category: linux
products: []
tags:
- ArmSoM
- Rockchip
- ツール
- rk_ddrbin_tool
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

![rk_ddrbin_tool](/assets/rockchip-tools/flows/ddrbin-tool-en.svg)

DDRバイナリは、Linuxが起動する前に、初期メモリの初期化を制御します。 `rk_ddrbin_tool` は、サポートされている DDR バイナリ内でサポートされているパラメーターを変更します。 ボードルーティング解析を交換したり、任意の互換性のないローダーを修復したりすることはありません。

## 2つのバージョンをチェックする {#check-two-versions-not-one}

ツールバージョンとDDRバイナリバージョンは別々です。 付属のガイドには、プラットフォーム/バージョンサポート行列が含まれている。未サポート行列エントリは、ファイルの名前を変更することによって互換性がありません。 元のバイナリと編集前のハッシュを保持します。

## 読み、変更、比較して下さい {#read-modify-compare}

バンドルされたテキストガイドは、これらの歴史のPX30 Pythonの例を与えます。

```text
./ddrbin_tool.py px30 ddrbin_param.txt px30_ddr_333MHz_v1.13.bin
./ddrbin_tool.py px30 -g gen_param.txt px30_ddr_333MHz_v1.15.bin
```

最初に、`ddrbin_param.txt` を適用します。2 番目のエクスポートは `-g` で値します。 これらは、すべてのパッケージ化されたGUIが`ddrbin_tool.py`またはPX30値が別のSoCに合うと主張するものではありません。 選択したパッケージに出荷された実際のインターフェイスを使用します。 Blank パラメータ値はテキストガイドに従ってデフォルトを保存します。

サポートされているバイナリバージョンとチップを選択し、サポートされている現在の設定をエクスポートし、コピー内の1つの文書化されたパラメータを変更します。 結果をボードのローダーに組み込む前に出力、ファイルサイズ、構成を比較します。 ツールバージョン、元の/出力ハッシュ、パラメータファイルを一緒に保持します。

## 結果のブートチェーンをテストする {#test-the-resulting-boot-chain}

メモリの初期化、コールド/ワームの起動、正しいボードの人口に関するDDRテスト計画を検証します。 編集者が承諾したファイルでは、タイミングのマージンや安定性が証明されていない。 シリアルコンソールの前のボードが停止する場合、既知の作業用ローダーで復元し、変更された設定を繰り返し変更するのではなく、繰り返し関連のないパラメータを変更します。

## 適応性・検証 {#applicability-and-verification}

付属のツールコレクションのドキュメンテーションベースのワークフローです。 ご使用前に基板、SOC、キャリア、SDK/BSP、ホストアーキテクチャを必ず確認します。 フラッシュ、プロビジョニング、書き込みやハードウェアテストの登録は行いません。 あらゆるArmSoM製品に対するサポートは、パッケージの可用性が確立しません。

## GitHubツールディレクトリ、バージョン、SHA-256 {#github-tool-directory-versions-and-sha-256}

マッチング GitHub ディレクトリを開き、必要なホスト/バージョンを選択し、ファイルハッシュを検証し、ディレクトリ全体を抽出します。 リポジトリディレクトリのオープンリンク

[GitHubでツールディレクトリを開きます](https://github.com/ArmSoM/rockchip-tools/tree/main/downloads/ddrbin-tool)

| プラットフォーム/バージョン | ファイル | SHA-256 |
|---|---|---|
| Linux/1.01 の | `rk_ddrbin_tool_V1.01.7z` | `db87698a90f620dcea6ab166af7d330dfb6f36e9b2cc9ec02dd000bf474b2212` |
| ウィンドウズ/1.07.2 | `rk_ddrBin_tool_V1.07.2.zip` | `618bd996e570cb2f94b2c714e53776c3edc6bad3211e6c377be3cfd45bc48bc1` |

[GitHub・catalog.json](https://github.com/ArmSoM/rockchip-tools/blob/main/catalog.json)・[SHA256SUMS](https://github.com/ArmSoM/rockchip-tools/blob/main/SHA256SUMS)

## ソース文書と数字 {#source-documents-and-figures}

- rk_ddrbin_tool 1.01 / 1.07.2パッケージ; ddrbin_tool_user_guide.txt; パラメータ/バージョンマトリックス

## 関連するワークフローを続行 {#continue-with-the-related-workflow}

- [RockchipDDR開発者ガイド:周波数、容量、検証、アイダイアグラムおよびECC](/ja/articles/037-rockchip-ddr/)
- [boot_merger:DDRとブートコンポーネントを混合することなくRockchipローダを用意](/ja/articles/rockchip-tool-boot-merger/)
- [DDR_UserTool 1.41: ボードのDRDテスト構成を選択](/ja/articles/rockchip-tool-ddr-user-tool/)
- [Rockchipツールのダウンロードとワークフローインデックス](/ja/articles/rockchip-tools-download-guide/)

## 正しいArmSoMボードのドキュメントを見つける {#find-the-correct-armsom-board-documentation}

板およびキャリアの条件のために、プロダクト マニュアルを最初に使用して下さい。 以下は、このアーカイブされたツールがこれらの製品で検証されているという声明ではなく、プラットフォーム参照です。

[ArmSoM Docs](https://docs.armsom.org/)・[Sige7](https://www.armsom.org/sige7)/ [Docs](https://docs.armsom.org/armsom-sige7)・ [CM5](https://www.armsom.org/cm5)/ [Docs](https://docs.armsom.org/armsom-cm5)

{% endraw %}
