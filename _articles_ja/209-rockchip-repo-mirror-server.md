---
title: Rockchipレポミラーサーバーの展開
description: Rockchipレポミラーサーバーの展開 — V1.0.0
excerpt: Rockchipレポミラーサーバーの展開
translation_key: 209-rockchip-repo-mirror-server
slug: 209-rockchip-repo-mirror-server
lang: ja
date: '2026-10-26'
author: ArmSoM 編集部 · Rockchip 資料に基づく
category: linux
products: []
tags:
- ArmSoM
- Rockchip
- ギトライト
- SDK
- リポジトリ
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

# Rockchipレポミラーサーバーの展開

ギトライトのセットアップとSDKミラーをカバーするRK-YH-YF-A00 V1.0.0(中国語/英語、6/7ページ)からのArmSoM開発ワークフロー参照。 ソースのアプリケータテーブルは、チップセットALLとカーネルALLを言います。これはホスト・サイド・マネジメントであり、すべてのボードのハードウェア・サポート・クレームではありません。 SDKアクセス、Git/Repo/SSH、サーバ管理権の既存取得は前提条件となります。 本記事では、Rockchipサーバーアクセスを一切付与しません。 口座、許可、コード同期、コマンドの実行は行いません。

ソースは、すべての5章とFAQが保持されます。 技術的な数字はありません。 RW+、RW、R = @allはソースの許可例です。 実際のアクセススコープをレビューして、製造使用前に確認します。 credential.helperストアはディスク上のプレーンテキストで認証情報を保存します。 ソース提案は、共有ホストや信頼されていないホストに盲目的ではなく、トレーサビリティのために保存されます。

## 1. . Gitoliteサーバーの設定 {#1-setup-a-gitolite-server}

Gitoliteアカウントを作成する

```text
sudo adduser git
sudo usermod -G sudo -a git
```

Gitoliteをダウンロードしてインストールする

```text
su git
git clone https://github.com/sitaramc/gitolite
mkdir $HOME/bin
./gitolite/install -to $HOME/bin
```

管理者権限を追加する git ユーザの ~/.ssh ディレクトリに 2 つのキーがあるはずです: RK キー: RK サーバーからコードを同期するために使用される。 Gitoliteキー:Gatoliteコードの権利管理のために使用される。 公開鍵の名前は、許可管理を容易にするために$username.pubの形で行われるように推奨されます。

```text
./bin/gitolite setup -pk ~/.ssh/$username.pub
```

## 2. . RKサーバーリポジトリの同期 {#2-synchronize-rk-server-repository}

### 2.1 RK Gitoliteのサーバー コードの同時性 {#21-rk-gitolite-server-code-synchronization}

以下は、コードの同期方法を説明するために、rk3326_linux5.10_release.xml を例に使用しています。

```text
# Code sync should work under repositories
cd repositories

# Sync rk3326_linux5.10_release.xml SDK
repo init --mirror --repo-url ssh://git@www.rockchip.com.cn/repo/rk/tools/repo \
-u ssh://git@www.rockchip.com.cn/linux/rockchip/platform/manifests \
-b linux -m rk3326_linux5.10_release.xml
# Sync the code
.repo/repo/repo sync -c

# Generate a list of SDK projects
.repo/repo/repo list -n > project.list
```

### 2.2 RK の Gerrit サーバー コードの同時性 {#22-rk-gerrit-server-code-synchronization}

以下は、コードの同期方法を説明するために、rk3562_linux_release.xml を例に使用しています。

```text
# Code sync should work under repositories
cd repositories

# Sync rk3562_linux_release.xml SDK
repo init --mirror --repo-url https://gerrit.rock-chips.com:8443/repo-release/tools/repo \
-u https://gerrit.rock-chips.com:8443/linux/rockchip/platform/manifests \
-b rk3562 -m rk3562_linux_release.xml
# Sync the code
.repo/repo/repo sync -c

# Generate a list of SDK projects
.repo/repo/repo list -n > project.list
```

## 3. . ジャイトライトの許可管理 {#3-gitolite-permission-management}

Gitoliteサーバーは、gitolite-adminと管理者ユーザーがssh://git@$HostIP/gitolite-adminを通じてリポジトリを管理し、$HostIPはGatoliteサーバーのIPです。 リポジトリのファイル構造は次のとおりです。

```text
.
├── conf
│   └── gitolite.conf     # A profile that records the repository and user permissions
└── keydir                # The public key that needs to open the authority needs to be added to this path
    ├──  git.pub          # public key of git
    └──  test.pub         # public key of test
```

グループ1、グループ2、ユーザー git およびテストと共に、RK リポジトリの一覧を Gitolite に追加します。

```text
# Preprocess the contents of project.list and add to gitolite.conf
sed -i 's/^/@linux\ =\ &/' project.list
echo "" >> ./conf/gitolite.conf
cat project.list >> ./conf/gitolite.conf
echo "" >> ./conf/gitolite.conf

# Adds the following at the end of gitolite.conf
@group1 = git
@group2 = test

repo @linux
        RW+ = @group1
        RW  = @group2
        R   = @all
```

## 4. . ミラーサーバからコードをダウンロード {#4-download-code-from-mirror-server}

上記手順をクリアした後、Gitor Server でSDKをダウンロードできます。 ダウンロードしたリポジトリアドレスは、Gitoliteサーバーに従って変更する必要があることに注意してください。通常、リポジトリディレクトリは、以下のアドレスからダウンロードできるrk3326_linux5.10_release.xml SDKなどのすべてのリポジトリのルートディレクトリです。

```text
repo init --repo-url ssh://git@$HostIP/repo \
-u ssh://git@$HostIP/rockchip/platform/manifests \
-b linux -m rk3326_linux5.10_release.xml
```

## 5. .. よくある質問 {#5-faq}

### 5.1 repo は、パスワードを繰り返しリクエストします。 {#51-repo-sync-repeatedly-asks-for-a-password}

これは、Gerritサーバーからコードを同期させる場合にのみ発生し、git config --global credential.helperストアで自動パスワード入力を有効にすることができます。

[Gitolite ソース](https://github.com/sitaramc/gitolite)

[ArmSoM Docs](https://docs.armsom.org/)

{% endraw %}
