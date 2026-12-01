---
title: ArmSoMRockchipツール:ダウンロードと24の実用的な使用ガイド
description: 必要な操作でツールを選択し、ホストプラットフォーム、バージョン、ソースマニュアル、ボード要件を確認してください。 こちらのコレクションには24個のツールファミリーと34個のダウンロード可能なパッケージが含まれている。 各ガイドは、GitHubのダウンロードと、4つの言語版が同じコマンドとハッシュを共有しています。
excerpt: 必要な操作でツールを選択し、ホストプラットフォーム、バージョン、ソースマニュアル、ボード要件を確認してください。 こちらのコレクションには24個のツールファミリーと34個のダウンロード可能なパッケージが含まれている。 各ガイドは、GitHubのダウンロードと、4つの言語版が同じコマンドとハッシュを共有しています。
translation_key: rockchip-tools-download-guide
slug: rockchip-tools-download-guide
lang: ja
date: '2026-11-15'
author: ArmSoM
category: linux
products: []
tags:
- Rockchip
- ArmSoM
- ツール
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

必要な操作でツールを選択し、ホストプラットフォーム、バージョン、ソースマニュアル、ボード要件を確認してください。 こちらのコレクションには24個のツールファミリーと34個のダウンロード可能なパッケージが含まれている。 各ガイドは、GitHubのダウンロードと、4つの言語版が同じコマンドとハッシュを共有しています。

## ダウンロード、バージョン、SHA-256 {#download-versions-and-sha-256}

[ArmSoM/ロックチップツール](https://github.com/ArmSoM/rockchip-tools)

- [RKDevToolのダウンロードとワークフロー:ローダー、パーティション、update.img](/ja/articles/rockchip-tool-rkdevtool/)
- [DriverAssitant 5.13:Windows上でRockusbとADBドライバをインストール](/ja/articles/rockchip-tool-driver-assistant/)
- [upgrade_tool ダウンロード: コマンドラインRockchipファームウェアワークフロー](/ja/articles/rockchip-tool-upgrade-tool/)
- [boot_merger:DDRとブートコンポーネントを混合することなくRockchipローダを用意](/ja/articles/rockchip-tool-boot-merger/)
- [Firmware_Merger:フラットRK、フラットGPT、コンパクトGPT画像](/ja/articles/rockchip-tool-firmware-merger/)
- [afptool と rkImageMaker: Rockchip update.img を理解してパッケージ化](/ja/articles/rockchip-tool-firmware-pack-tools/)
- [Linux_Diff_Firmware:Rockchipの差動OTAパッケージをビルド](/ja/articles/rockchip-tool-diff-firmware/)
- [DDR帯域幅ツール:メモリトラフィックを測定し、Rockchipカウンターを解釈](/ja/articles/rockchip-tool-ddr-bandwidth/)
- [DDR_UserTool 1.41: ボードのDRDテスト構成を選択](/ja/articles/rockchip-tool-ddr-user-tool/)
- [rk_ddrbin_tool: DDR初期化パラメータの検査と変更](/ja/articles/rockchip-tool-ddrbin-tool/)
- [PinDebug:Rockchip IOMUX、GPIOおよび電圧ドメインの点検](/ja/articles/rockchip-tool-pin-debug/)
- [USB SQツール1.5:USB 眼科診断から PHY 設定](/ja/articles/rockchip-tool-usb-sq-tool/)
- [rk_sign_tool と sign_tool: 署名済みのRockchipファームウェアの準備と検証](/ja/articles/rockchip-tool-rk-sign-tool/)
- [SecureBootTool 1.85:歴史あるRockchipセキュアブートワークフローを理解します](/ja/articles/rockchip-tool-secureboot-tool/)
- [Linux SecurityAVB: キー、署名されたブート画像とバージョンの境界](/ja/articles/rockchip-tool-linux-avb/)
- [Linux SecurityDM: dm-verity と暗号化されたrootfs パッケージの検査](/ja/articles/rockchip-tool-linux-dm/)
- [BoardProofTool 1.01:ダウンロード、CPU IDの処理と統合チェックリスト](/ja/articles/rockchip-tool-board-proof/)
- [EfuseTool 1.42: トレーサブルセキュアブートプロビジョニングステーションを用意](/ja/articles/rockchip-tool-efuse-tool/)
- [ParameterTool 1.2: フラッシュする前にRockchipのパーティションパラメータを見直し](/ja/articles/rockchip-tool-parameter-tool/)
- [RKDevInfoWriteTool:管理されたシリアル番号とMACのプロビジョニング](/ja/articles/rockchip-tool-devinfo-write/)
- [RKPCBATool 1.2.1:Linuxボードの機能テストとオペレータチェックの設定](/ja/articles/rockchip-tool-pcba-tool/)
- [HDCPキーライター:パッケージ認証キーと制御デバイスプロビジョニング](/ja/articles/rockchip-tool-hdcp-key-writer/)
- [SDDiskTool 1.78:SDのブート、改善およびPCBA媒体を区別して下さい](/ja/articles/rockchip-tool-sd-disk-tool/)
- [programmer_image_tool:eMMC、SPI NOR、NANDプログラマのupdate.imgを変換](/ja/articles/rockchip-tool-programmer-image-tool/)

## 適応性・検証 {#applicability-and-verification}

付属のツールコレクションのドキュメンテーションベースのワークフローです。 ご使用前に基板、SOC、キャリア、SDK/BSP、ホストアーキテクチャを必ず確認します。 フラッシュ、プロビジョニング、書き込みやハードウェアテストの登録は行いません。 あらゆるArmSoM製品に対するサポートは、パッケージの可用性が確立しません。

マッチングアーカイブをダウンロードし、ハッシュを検証し、ディレクトリ全体を抽出します。 分割Linux PinDebugのアーカイブについては、リンクされた再構築手順に従ってください。下のハッシュは再構築されたファイルです。

[SHA256SUMS](https://github.com/ArmSoM/rockchip-tools/blob/main/SHA256SUMS)

ツールの記事では、手順、パラメータ、図を直接提供します。 ツールリンクは、マッチングGitHubディレクトリを開き、リーダーはプラットフォーム/バージョンを選択できるようにします。 完全なPCBAの手動は既存の技術的な記事を再利用します。
