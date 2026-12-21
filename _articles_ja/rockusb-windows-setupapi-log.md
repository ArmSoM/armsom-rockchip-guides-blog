---
title: "Rockchip Driver Assistant 導入後も RKDevTool がボードを検出しないときの確認方法"
description: "Windows のデバイス マネージャーと SetupAPI ログを使い、USB の検出、ドライバーの割り当て、ボードの起動モードを順に確認します。"
excerpt: "Windows のデバイス マネージャーと SetupAPI ログを使い、USB の検出、ドライバーの割り当て、ボードの起動モードを順に確認します。"
translation_key: "rockusb-windows-setupapi-log"
slug: "rockusb-windows-setupapi-log"
lang: "ja"
date: "2026-12-08"
author: "ArmSoM"
category: "linux"
products: []
tags: ["Rockusb", "Windows", "RKDevTool", "SetupAPI"]
image: "/assets/guides-20261208/rockusb-en.webp"
social_image: "/assets/guides-20261208/rockusb-en.webp"
social_image_alt: "ドライバーのインストールとボード検出の流れ"
---

RKDevTool の一覧が空なら、書き込みを始める前に三つ確認できます。Windows は新しい USB デバイスを検出したか、どのドライバーを割り当てたか、ボードはダウンロードモードに入っているか、の三点です。ボードを一台だけ接続し、その時刻を控えます。

![ドライバーのインストールとボード検出の流れ](/assets/guides-20261208/rockusb-en.webp)

## デバイス マネージャーで接続時の変化を見る

**［表示］→［デバイス（接続別）］** を選びます。ボードのマニュアルで指定された端子を、データ通信を確認済みのケーブルで PC に直結します。新しく現れたデバイスのプロパティを開き、状態と［詳細］のハードウェア ID を記録します。表示名はドライバーや Windows の言語によって変わります。

| 接続時の変化 | 次に確認すること |
| --- | --- |
| デバイス ツリーが変化しない | ボードの電源と端子を確認し、ケーブルを別の機器で試します。 |
| 不明なデバイスや警告マークが現れる | 状態コードを控え、同時刻のインストールログを探します。 |
| Android ADB インターフェースが現れる | 起動中の Android が USB 機能を公開しています。マニュアルに従って Loader モードに入り、再検出を確認します。 |
| RKDevTool に Loader または Maskrom と表示される | ボードの識別は完了です。その後のエラーはイメージと書き込み先を調べます。 |

## ログから選択されたドライバーを特定する

次のコマンドを PowerShell で実行します。記録したハードウェア ID を検索し、接続時刻に対応する区間を読みます。

```powershell
notepad "$env:windir\inf\setupapi.dev.log"
```

デバイス インスタンス、選ばれた INF、インストール結果を保存します。以前のドライバーを再利用したときは、新しいインストール記録がない場合があります。プロパティの［ドライバー］で提供元とバージョンを確認してください。対応ドライバーが見つからなければパッケージのアーキテクチャと署名を確認し、正しく割り当てられていれば再インストールする前に PC の別の直結ポートで試します。 [Microsoft の SetupAPI ログ資料](https://learn.microsoft.com/en-us/windows-hardware/drivers/install/setupapi-device-installation-log-entries)

サポートにはボードのリビジョン、使用端子、Loader への入り方、同じ試行での Windows と RKDevTool の表示を伝えます。ストレージに書き込まずにどこで検出が止まったか再現できます。 [ArmSoM ドライバーパッケージ](https://github.com/ArmSoM/rockchip-tools/tree/main/downloads/driver-assistant) · [Driver Assistant の導入手順](/ja/articles/rockchip-tool-driver-assistant/)
