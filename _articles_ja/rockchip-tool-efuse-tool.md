---
title: 'EfuseTool 1.42: トレーサブルセキュアブートプロビジョニングステーションを用意する'
description: EfuseToolは、公開鍵ハッシュなどのセキュリティ情報を書き込みに関連しています。 eFuse/OTP状態が不リバーシブルな状態になる場合があります。
excerpt: EfuseToolは、公開鍵ハッシュなどのセキュリティ情報を書き込みに関連しています。 eFuse/OTP状態が不リバーシブルな状態になる場合があります。
translation_key: rockchip-tool-efuse-tool
slug: rockchip-tool-efuse-tool
lang: ja
date: '2026-11-15'
author: ArmSoM
category: linux
products: []
tags:
- ArmSoM
- Rockchip
- ツール
- イーフスツール
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

![イーフスツール](/assets/rockchip-tools/flows/efuse-tool-en.svg)

EfuseToolは、公開鍵ハッシュなどのセキュリティ情報を書き込みに関連しています。 eFuse/OTP状態が不リバーシブルな状態になる場合があります。 通常の回復フラッシャーの代替としてではなく、ボード固有のプロビジョニング手順内でのみ使用されるべきです。

## パッケージが実際に文書を記述するもの {#what-the-package-actually-documents}

1.42 リビジョン ノートは、356X サポートを追加します。以前のエントリは、RK3288/RK3399とRK3229Pの公開鍵ハッシュの問題を修正しました。 これにより、新しいSOCがサポートされていない歴史があります。 完全なスタンドアローンPDFは、このパッケージに見つかりませんでした。言語リソースは、ファームウェアの読み込み、デバイスID、デバイスごとのステータス、キーハッシュ書き込み/読み取り/コンパイルエラーを明示します。

## 駅の準備 {#prepare-the-station}

承認されたファームウェアを確認し、デバイスを接続する前に公開鍵の身元を登録します。 ファームウェアとローダーのバージョン、ツールバージョン、USBトポロジー、ターゲットボードのリビジョンを録画します。 付属のヘルプリクエストとして、ツールによって示されているIDに対して、各物理的なUSBポートをラベル付けします。 指定されたエンジニアリングサンプルのプロセスを最初に検証します。

## 不可逆ステップをコントロール {#control-the-irreversible-step}

製造手順の別の承認ポイントとして署名、署名検証、ヒューズのプロビジョニングを保ちましょう。 別のチップから安全なレジスタアドレスやキーの長さを差し込みません。 UIの「ファームウェアが符号化されていない」または「公開鍵ハッシュの処理に失敗した」エラーは、検証を迂回しないアーティファクト/キーの関係を修正する必要があります。

## デバイスごとのレコード結果 {#record-outcomes-per-device}

デバイス ID を保存します。, 主要な指紋を意図しました。, 動作状況とその後のブート/回復結果. 再試行は、デバイスの現在の状態を考慮する必要があります。 タイムアウト後の暫定を繰り返してはいけない。 供給されたUIの用語は、検証済みのユニバーサルクリックバイクリック手順ではなく、利用可能なステージの証拠です。このガイドではヒューズはプログラムされていません。

## 適応性・検証 {#applicability-and-verification}

付属のツールコレクションのドキュメンテーションベースのワークフローです。 ご使用前に基板、SOC、キャリア、SDK/BSP、ホストアーキテクチャを必ず確認します。 フラッシュ、プロビジョニング、書き込みやハードウェアテストの登録は行いません。 あらゆるArmSoM製品に対するサポートは、パッケージの可用性が確立しません。

## GitHubツールディレクトリ、バージョン、SHA-256 {#github-tool-directory-versions-and-sha-256}

マッチング GitHub ディレクトリを開き、必要なホスト/バージョンを選択し、ファイルハッシュを検証し、ディレクトリ全体を抽出します。 リポジトリディレクトリのオープンリンク

[GitHubでツールディレクトリを開きます](https://github.com/ArmSoM/rockchip-tools/tree/main/downloads/efuse-tool)

| プラットフォーム/バージョン | ファイル | SHA-256 |
|---|---|---|
| ウィンドウズ/1.42 | `EfuseTool_v1.42.zip` | `abb81d072ad6a7cec31d7a7c5a3f72d9bfe57544ee4d8715e4c031b4bd780fc9` |

[GitHub・catalog.json](https://github.com/ArmSoM/rockchip-tools/blob/main/catalog.json)・[SHA256SUMS](https://github.com/ArmSoM/rockchip-tools/blob/main/SHA256SUMS)

## ソース文書と数字 {#source-documents-and-figures}

- EfuseTool_v1.42.zip: revision.txt と Language/English.ini

## 関連するワークフローを続行 {#continue-with-the-related-workflow}

- [rk_sign_tool と sign_tool: 署名済みのRockchipファームウェアの準備と検証](/ja/articles/rockchip-tool-rk-sign-tool/)
- [SecureBootTool 1.85:歴史あるRockchipセキュアブートワークフローを理解します](/ja/articles/rockchip-tool-secureboot-tool/)
- [Rockchipセキュアブートアプリケーションガイド:署名、eFuse、OTP、検証](/ja/articles/105-rockchip-secure-boot/)
- [Rockchipツールのダウンロードとワークフローインデックス](/ja/articles/rockchip-tools-download-guide/)

## 正しいArmSoMボードのドキュメントを見つける {#find-the-correct-armsom-board-documentation}

板およびキャリアの条件のために、プロダクト マニュアルを最初に使用して下さい。 以下は、このアーカイブされたツールがこれらの製品で検証されているという声明ではなく、プラットフォーム参照です。

[ArmSoM Docs](https://docs.armsom.org/)・[Sige7](https://www.armsom.org/sige7)/ [Docs](https://docs.armsom.org/armsom-sige7)・ [CM5](https://www.armsom.org/cm5)/ [Docs](https://docs.armsom.org/armsom-cm5)

{% endraw %}
