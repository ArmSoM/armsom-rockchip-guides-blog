---
title: DriverAssitant 5.13:WindowsにRockusbおよびADBのドライバーを取付けて下さい
description: Windowsが間違ったドライバをバインドしている場合、書き込みアプリケーションはボードと通信できません。
excerpt: Windowsが間違ったドライバをバインドしている場合、書き込みアプリケーションはボードと通信できません。
translation_key: rockchip-tool-driver-assistant
slug: rockchip-tool-driver-assistant
lang: ja
date: '2026-11-15'
author: ArmSoM
category: linux
products: []
tags:
- ArmSoM
- Rockchip
- ツール
- ドライバーアセット
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

![ドライバーアセット](/assets/rockchip-tools/flows/driver-assistant-en.svg)

Windowsが間違ったドライバをバインドしている場合、書き込みアプリケーションはボードと通信できません。 DriverAssitantは、RockchipUSBドライバのインストールと削除を提供します。 ファームウェアのフラッシュャではなく、ホストの準備ステップです。

## 完全なパッケージを使用する {#use-the-complete-package}

インストーラーの横にあるドライバーフォルダをキープします。 付属のREADMEは、ドライバのプリインストールを記述し、新しいパッケージをインストールする前に、古いドライバをアンインストールすることを推奨します。 ドライバーのインストールの管理者承認を取得する。システムセキュリティを無効化しないだけで、互換性のないドライバーがロードできるようにします。

過去のREADMEは、Windows XP、7、8、10、32/64ビットのバリエーションでリストします。 リストは、Windows 11のサポートや、Arm上のWindowsとの互換性を確立しません。 実際のドライバーアーキテクチャと、意図したホストに署名することを確認してください。

## インストールと認識シーケンス {#installation-and-recognition-sequence}

1. 変更前に、デバイスマネージャで既存のドライバ/providerを録画します。
2. パッケージの交換手順に従って、提供されたドライバーパッケージをインストールしたときに、古いRockchipドライバを削除します。
3. ドキュメントされたUSBデータポートを介して1つのボードを接続します。 Rockusb 操作用のボードの loader または Maskrom モードを入力します。
4. デバイスマネージャを列挙するエラーを調べます。 RKDevTool か `upgrade_tool ld` がそのボードを見たかどうかを確認します。
5. ADB を使用する場合は、ADB で OS を起動し、承認します。 Rockusb ドライバーは、ファームウェアイメージ内で ADB サービスを作成することができません。

## 正しい問題を解決する {#resolve-the-right-problem}

ドライバーの設置後には電源専用ケーブルがデータケーブルになりません。 欠落した装置はまた間違ったコネクター、不十分な供給または間違ったブート モードを意味します。 Windows でリストされているデバイスが、アプリケーションから送信され、ドライバーのバインディングとツールバージョンをチェックします。 ADB 認可の問題は、実行中の OS に属しています。 マスロムの回復は、ブートパスに属します。

## 再現可能なワークステーションをキープ {#keep-a-reproducible-workstation}

インストーラーのバージョン、Windowsビルドとアーキテクチャ、USBコントローラー、ボードモード、最終ドライバ名を記録します。 デバイスの完全なハブを接続する前に、1つのボードをテストします。 準備中は、Windowsドライバのインストールは行いません。

## 適応性・検証 {#applicability-and-verification}

付属のツールコレクションのドキュメンテーションベースのワークフローです。 ご使用前に基板、SOC、キャリア、SDK/BSP、ホストアーキテクチャを必ず確認します。 フラッシュ、プロビジョニング、書き込みやハードウェアテストの登録は行いません。 あらゆるArmSoM製品に対するサポートは、パッケージの可用性が確立しません。

## GitHubツールディレクトリ、バージョン、SHA-256 {#github-tool-directory-versions-and-sha-256}

マッチング GitHub ディレクトリを開き、必要なホスト/バージョンを選択し、ファイルハッシュを検証し、ディレクトリ全体を抽出します。 リポジトリディレクトリのオープンリンク

[GitHubでツールディレクトリを開きます](https://github.com/ArmSoM/rockchip-tools/tree/main/downloads/driver-assistant)

| プラットフォーム/バージョン | ファイル | SHA-256 |
|---|---|---|
| ウィンドウズ/ 5.13 | `DriverAssitant_v5.13.zip` | `b2cabce5ab23551d8649c1201ef741fd73c8326044b78edac5439f013f034ff9` |

[GitHub・catalog.json](https://github.com/ArmSoM/rockchip-tools/blob/main/catalog.json)・[SHA256SUMS](https://github.com/ArmSoM/rockchip-tools/blob/main/SHA256SUMS)

## ソース文書と数字 {#source-documents-and-figures}

- DriverAssitant_v5.13.zip: 読み出しとパッケージ化されたドライバーディレクトリ

## 関連するワークフローを続行 {#continue-with-the-related-workflow}

- [RKDevToolのダウンロードとワークフロー:ローダー、パーティション、update.img](/ja/articles/rockchip-tool-rkdevtool/)
- [upgrade_tool ダウンロード: コマンドラインRockchipファームウェアワークフロー](/ja/articles/rockchip-tool-upgrade-tool/)
- [Rockchipツールのダウンロードとワークフローインデックス](/ja/articles/rockchip-tools-download-guide/)

## 正しいArmSoMボードのドキュメントを見つける {#find-the-correct-armsom-board-documentation}

板およびキャリアの条件のために、プロダクト マニュアルを最初に使用して下さい。 以下は、このアーカイブされたツールがこれらの製品で検証されているという声明ではなく、プラットフォーム参照です。

[ArmSoM Docs](https://docs.armsom.org/)・[Sige7](https://www.armsom.org/sige7)/ [Docs](https://docs.armsom.org/armsom-sige7)・ [CM5](https://www.armsom.org/cm5)/ [Docs](https://docs.armsom.org/armsom-cm5)

{% endraw %}
