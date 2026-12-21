---
title: 'Rockchip Android14 SDK: ソース、ビルド、フラッシュ、構成'
description: 'Rockchip Android14 SDK: ソース、ビルド、フラッシュ、構成'
excerpt: 'Rockchip Android14 SDK: ソース、ビルド、フラッシュ、構成'
translation_key: 245-rockchip-android14-sdk
slug: 245-rockchip-android14-sdk
lang: ja
date: '2026-10-26'
author: ArmSoM 編集部 · Rockchip 資料に基づく
category: android
products: []
tags:
- ArmSoM
- Rockchip
- アンドロイド
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

# Rockchip Android14 SDK: ソース、ビルド、フラッシュ、構成

ソース: Rockchip Android14.0 SDK 開発者ガイド、中国 RK-KF-YF-776 (58 ページ) と英語 RK-KF-YF-777 (63 ページ)、V1.4.0 の両方。 中国語の技術的なコンテンツはメインラインです。英語固有の情報と競合は、それと一緒に指摘されています。 ソースハードウェア/サポートステートメントは、ArmSoMテストではなく、Rockchip開発プラットフォームに関心を寄せています。 コマンドはドキュメントの例を保持し、実行されていない。 フラッシュ、パーティションの変更、ヒューズプログラミング、および公開コードは、ターゲット固有のレビュー、バックアップ、および承認が必要です。 歴史上のリンクと「最新」のステートメントは、現在の可用性チェックではありません。

## サポートされているチップ {#supported-chips}

| チップ | サポート | SDKリリース |
| --- | --- | --- |
| RK3562 | サポートされています | RKR1 |
| RK3568 | サポートされています | RKR2 |
| RK3566 | サポートされています | RKR2 |
| RK3326 | サポートされています | RKR2 |
| PX30 | サポートされています | RKR3 |
| RK3326-S | サポートされています | RKR3 |
| PX30-S | サポートされています | RKR3 |
| RK3588 | サポートされています | RKR4 |
| RK3588S | サポートされています | RKR4 |
| RK3399 | サポートされています | RKR5 |

RKR2 としてサポート表は RK3326 を、リリース履歴の技術的な記述が RK3326/RK3326-S/PX30/PX30-S である一方、RKR3 の。 矛盾は保持されます。 RKR1はRK3562、RKR2 RK3566/RK3568、RKR4 RK3588/RK3588SおよびRKR5 RK3399を加えました。

## SDK ソースのダウンロード {#download-sdk-sources}

通常のマニフェスト、またはあなたの許可がエクスプレスをカバーする場合はエクスプレスマニフェストを初期化します。 サーバミラーは --mirror を追加します。 repo は Google の Python の wrapper で、Git の周りでは Android リポジトリをダウンロード/管理できます。 Rockchipの技術的な連絡先は、チェックアウトを加速するために初期の分割アーカイブを供給することができます。 それを解凍し、ローカルに同期し、現在のブランチをリモートで同期させます。

```sh
repo init --repo-url https://gerrit.rock-chips.com:8443/repo-release/tools/repo -u https://gerrit.rock-chips.com:8443/Android_U/manifests -b master -m Android14.xml
repo init --repo-url https://gerrit.rock-chips.com:8443/repo-release/tools/repo -u https://gerrit.rock-chips.com:8443/Android_U/manifests -b master -m Android14_Express.xml
repo init --repo-url https://gerrit.rock-chips.com:8443/repo-release/tools/repo -u https://gerrit.rock-chips.com:8443/Android_U/manifests -b master -m Android14.xml --mirror
repo init --repo-url https://gerrit.rock-chips.com:8443/repo-release/tools/repo -u https://gerrit.rock-chips.com:8443/Android_U/manifests -b master -m Android14_Express.xml --mirror
```

```sh
git clone https://gerrit.rock-chips.com:8443/repo-release/tools/repo
mkdir Rockchip_Android14.0_SDK_RELEASE
cat Rockchip_Android14.0_SDK_RELEASE.tar.gz* | tar -zx -C Rockchip_Android14.0_SDK_RELEASE
cd Rockchip_Android14.0_SDK_RELEASE
.repo/repo/repo sync -l
.repo/repo/repo sync -c
```

## 独自のリポジトリサーバ:環境とGitolite {#own-repo-server-environment-and-gitolite}

リモートログイン、リポジトリのgit、キー管理用のKeychain用のopensh-serverをインストールします。 サーバアドレスは10.10.10.206です。 専用のgitアカウントを作成し、ログインします。 ソースは、その~/.ssh/authorized_keysを空か不在に要求します。既存のアカウントのアクセスキーを消去しないでください。新しい専用のアカウントを使用して、アクセスを最初に見直します。 管理者の公開鍵を~/YourName.pubにコピーし、Gitoliteをクローンし、~/binを作成し、管理者をインストールして確立します。 インストールはGatoliteバージョンによって異なります。マッチングソースのドキュメントを参照してください。

```sh
sudo apt-get install openssh-server git keychain
sudo adduser --system --shell /bin/bash --group git
sudo passwd git
# Log in as git; copy the administrator public key to ~/YourName.pub
git clone https://github.com/sitaramc/gitolite.git
mkdir -p ~/bin
gitolite/install -to ~/bin
~/bin/gitolite setup -pk YourName.pub
```

クライアントでは、各ユーザーの公開鍵をキーダーにコピーし、管理者グループを定義して、Gitolite-adminでRW+を付与するためにconf/gitolite.confを編集します。

```sh
git clone ssh://git@10.10.10.206/gitolite-admin.git
cp username.pub keydir/username.pub
vi conf/gitolite.conf
```

```text
@admin = admin1 admin2 admin3
repo gitolite-admin
    RW+ = @admin
```

## リポジトリミラーを作成する {#create-the-repository-mirror}

Server: git としてログインし、作業ルートでリポジトリをダウンロードし、RK_Android14_mirror を作成/エンターして、ミラーを初期化し、リポジトリグループ権限を生成します。 クライアント: android_u.confをgitolite-admin/conf/にコピーし、ユーザー/admin権限を追加し、gitolite.confからそれを含めて、独自のマニフェストリポジトリを登録します。 中国語は、@android_uとandroid_u.confを使用しています。英語は、sedコマンドで@android_tを持ち、コピーしたファイルandroid_r.confを呼び出します。 これらは、交換可能な名前ではなく、ソースの競合です。

```sh
git clone https://gerrit.rock-chips.com:8443/repo-release/tools/repo
mkdir RK_Android14_mirror
cd RK_Android14_mirror
repo init --repo-url https://gerrit.rock-chips.com:8443/repo-release/tools/repo -u https://gerrit.rock-chips.com:8443/Android_U/manifests -b master -m Android14.xml --mirror
.repo/repo/repo list -n > android_u.conf
sed -i 's/^/@android_u = RK_Android14_mirror\/&/g' android_u.conf
```

```text
# conf/android_u.conf
@usergroup = user1 user2 user3
repo @android_u
    R = @usergroup
    RW+ = @admin

# conf/gitolite.conf
include "android_u.conf"

# additional source example in conf/android_u.conf
@android_u = Android_T/manifests_xxx
```

## 公開する manifest {#publish-your-manifest}

クライアントでは、新しく元のマニフェストリポジトリをクローン化し、元のマニフェストファイルをmanifests_xxxにコピーし、gitステータスを調べ、ローカルでコミットしてマスターを押します。 その後、Android14を作成し、同僚と共有するために、独自のサーバーリンクを使用してリポジトリを初期化します。 ソースコード例では、Android_T、Android_u、Android_U、CD manifests_xxx後のコピーコマンドを組み合わせて、実際の作業ディレクトリに対してチェックしなければならないパスを使用します。 上記のようなサブディレクトリを保存します。*.xml のコピーは、それらを再現しません。 以下は、このタスクで実行されるコマンドではなく、ソース例です。

```sh
git clone ssh://git@10.10.10.206/Android_u/manifests_xxx.git
git clone ssh://git@10.10.10.206/Android_U/manifests.git
cd manifests_xxx
cp -rf manifests/*.xml manifests_xxx/
git status
```

```text
Android14.xml
Android14_Express.xml
default.xml
include/rk3562_repository.xml
include/rk_checkout_from_aosp.xml
include/rk_modules_repository.xml
remote.xml
remove_u.xml
remove_unused.xml
```

```sh
git add -A
git commit -m "init xxx"
git push origin master:master
git clone https://gerrit.rock-chips.com:8443/repo-release/tools/repo
mkdir Android14
cd Android14
~/repo/repo init -u ssh://git@10.10.10.206/Android_U/manifests_xxx.git -m Android14.xml
```

## 枝やコードの変更を独自のものに {#own-branches-and-code-changes}

ほとんどのリポジトリは RK のデフォルトブランチを使用します。 変更するには、ディレクトリ(kernel-6.1 ここ)を入力し、リモート/m/master から xxx_branch を作成し、リモート rk29 (Tab はリモート名を完了できます) にプッシュします。 .repo/manifests では、カーネルを検索してプロジェクト XML を見つけ、xxx_branch でリビジョンを置き換えます。 コミット/プッシュは、同僚がブランチを同期させ、そのブランチに製品の変更をコミットし、xxx_branchに直接プッシュします。 diffのカーネルパスとandroid-1s.0タグは、元の履歴リテラルで、修正された仮定ではありません。

```sh
cd kernel-6.1
git checkout remotes/m/master -b xxx_branch
git push rk29 xxx_branch:xxx_branch
cd .repo/manifests
```

```diff
--- a/include/rk_modules_repository.xml
+++ b/include/rk_modules_repository.xml
@@ -10,7 +10,7 @@
<project path="hardware/rockchip/libgraphicpolicy"
name="rk/hardware/rk29/libgraphicpolicy" remote="rk"
revision="refs/tags/android-1s.0-mid-rkr1" />
<project path="hardware/rockchip/libhwjpeg" name="rk/hardware/rk29/libhwjpeg"
remote="rk" revision="refs/tags/android-14.0-mid-rkr1"/>
<project path="u-boot" name="rk/u-boot" remote="rk"
revision="refs/tags/android-14.0-mid-rkr1"/>
- <project path="kernel" name="rk/kernel" remote="rk29"
revision="refs/tags/android-14.0-mid-rkr1"/>
+ <project path="kernel" name="rk/kernel" remote="rk29" revision="xxx_branch"/>
<project path="bootable/recovery/rkupdate"
name="platform/bootable/recovery/rk_update" remote="rk"
revision="refs/tags/android-14.0-mid-rkr1"/>
<project path="bootable/recovery/rkutility"
name="platform/bootable/recovery/rk_utility" remote="rk"
revision="refs/tags/android-14.0-mid-rkr1"/>
```

```sh
git add include/rk_modules_repository.xml
git commit -m "change kernel branch on xxx_branch"
git push origin default:master
```

## RK の更新を同期 {#synchronize-rk-updates}

最初に、サーバー上でミラーを同期させます。 クライアントでは、RKのオリジナルマニフェストを取得し、manifests_xxxと比較し、タグの更新とリポジトリの追加/削除をマージします。 その結果をマニフェストに見直し、押します。 ローカルのブランチされたリポジトリを識別します。 各々にリモートブランチを調べ、リモートからローカルブランチを作成、RKタグを調べ、意図したリリースをマージし、すべての競合を解決し、製品ブランチにプッシュします。 ブランチされたリポジトリごとに繰り返します。 サンプル名 Android10/11 と宣言する android-14.0-mid-rkr1 “latest” その時点で; これは、RKR5バージョンスコープを上書きしません。 示されたリモート/m/xxx_branchチェックアウトは、表示されたリモート/m/マスターのエイリアスと異なる:使用前に利用可能な refs を確認します。 Kernel6.1 ソースはカーネル6.1/で動作します。

```sh
cd RK_Android14_mirror
.repo/repo/repo sync -c
git clone //10.10.10.206/wlq/test/manifests.git
```

```text
wlq@wlq:~/home1/test2/kernel-6.1$ git branch -av
* android-11.0-mid-rkr7 0bde59fad73a ARM: configs: rockchip_defconfig enable
ION_CMA_HEAP
xxx_branch 0bde59fad73a ARM: configs: rockchip_defconfig enable
ION_CMA_HEAP
remotes/m/master -> rk29/xxx_branch
remotes/rk29/xxx_branch 0bde59fad73a ARM: configs: rockchip_defconfig enable
ION_CMA_HEAP
```

```sh
git checkout remotes/m/xxx_branch -b local_xxx_branch
```

```text
wlq@wlq:~/home1/test2/kernel$ git tag | grep rkr
android-10.0-mid-rkr1
android-10.0-mid-rkr10
android-10.0-mid-rkr11
android-10.0-mid-rkr13
android-10.0-mid-rkr2
android-10.0-mid-rkr3
android-10.0-mid-rkr4
android-10.0-mid-rkr5
android-10.0-mid-rkr6
android-10.0-mid-rkr7
android-10.0-mid-rkr8
android-10.0-mid-rkr9
android-11.0-ebook-rkr1
android-11.0-ebook-rkr2
android-11.0-ebook-rkr3
android-11.0-ebook-rkr4
android-11.0-ebook-rkr5
android-11.0-ebook-rkr6
android-11.0-mid-rkr1
android-11.0-mid-rkr2
android-11.0-mid-rkr3
android-11.0-mid-rkr4
android-11.0-mid-rkr4.1
android-11.0-mid-rkr5
android-11.0-mid-rkr6
android-11.0-mid-rkr7
android-11.0-mid-rkr7-prev
android-11.0-mid-rkr8
android-14.0-mid-rkr1
```

```sh
git merge android-14.0-mid-rkr1
# Resolve any conflicts before pushing
git push rk29 local_xxx_branch:xxx_branch
```

## ランチターゲット {#lunch-targets}

以下に示すすべてのターゲットは、デフォルトと64ビットのみでGKI対応であるAndroid14です。 ユーザーは、ソースの説明がターゲットサフィックスを矛盾する場合を除き、開発/デバッグのための生産、ユーザーデバッグのためにあります。 GO/2GB とハードウェアのノートは、名前から推測するのではなく、行ごとに保持されます。

| ターゲット | チップ | ハードウェア/構成 | 目的を造ります |
| --- | --- | --- | --- |
| rk3588_uユーザー | RK3588 | 開発ボード | 制作・ユーザー |
| rk3588_u ユーザデバッグ | RK3588 | 開発ボード | 開発/ユーザーデバッグ |
| rk3588s_uユーザー | RK3588S | 開発ボード | 制作・ユーザー |
| rk3588s_u ユーザデバッグ | RK3588S | 開発ボード | 開発/ユーザーデバッグ |
| rk3562_uユーザー | RK3562 | 開発ボード | 制作・ユーザー |
| rk3562_u ユーザデバッグ | RK3562 | 開発ボード | 開発/ユーザーデバッグ |
| rk3562_ugoユーザー | RK3562 | 2GB、GO が有効 | 制作・ユーザー |
| rk3562_ugo ユーザデバッグ | RK3562 | 2GB、GO が有効 | 開発/ユーザーデバッグ |
| rk3566_ugoユーザー | RK3566 | 2GB、GO が有効 | 制作・ユーザー |
| rk3566_ugo ユーザデバッグ | RK3566 | 2GB、GO が有効 | 開発/ユーザーデバッグ |
| rk3566_uユーザー | RK3566 | 開発ボード | 制作・ユーザー |
| rk3566_u ユーザデバッグ | RK3566 | 開発ボード | 開発/ユーザーデバッグ |
| rk3568_uユーザー | RK3568 | 開発ボード | 制作・ユーザー |
| rk3568_u ユーザデバッグ | RK3568 | 開発ボード | 開発/ユーザーデバッグ |
| rk3326_ugo ユーザデバッグ | RK3326/RK3326-S | 開発ボード | 開発/ユーザーデバッグ |
| rk3326_ugoユーザー | RK3326/RK3326-S | 2GB、GO が有効 | 制作・ユーザー |
| rk3326_u ユーザデバッグ | RK3326/RK3326-S | 開発ボード | 開発/ユーザーデバッグ |
| rk3326_uユーザー | RK3326/RK3326-S | 開発ボード、CNで有効に | 制作・ユーザー |
| PX30_u ユーザデバッグ | PX30/PX30-S | 開発ボード | CN はユーザ/プロダクションを言います。EN はユーザデバッグ/デベロッパーメントを言います |
| PX30_uユーザー | PX30/PX30-S | 開発ボード | 制作・ユーザー |
| rk3399_u ユーザデバッグ | RK3399 | CN:産業板および掘削機;EN:開発板 | CN:user/production; EN:userdebug/development |
| rk3399_uユーザー | RK3399 | CN:産業板および掘削機;EN:開発板 | 制作・ユーザー |

のために rk3326_ugo -userdebug、EN はさらに指定します 2GB CNがEVBだけを記述するところを有効にしてGO rk3326_u - ユーザは、CN GO で有効化されたステートメントを omits に omits します。 エントリー PX30 ハードウェアのプロスはX30を言いますが、チップの列は言う PX30 . . . これらの違いは、無声に統一されていない。

## ワンコンマンドビルド {#one-command-build}

環境を設定し、構築前にプラットフォームを選択します。 CN は rk3588_u-userdebug を使用します。EN はバージョンの不一致として保持される旧バージョンの rk3588_t-userdebug を示しています。

```sh
source build/envsetup.sh
lunch rk3588_u-userdebug
./build.sh -UKAup
```

| 選択オプション | 意味 |
| --- | --- |
| -U | Uボットの構築 |
| -C | カーネルをClangでビルドする |
| -K | カーネルの構築 |
| -A | Android の構築 |
| -p | パッケージイメージ |
| -o | OTAパッケージの作成 |
| -u | update.img をビルドする |
| -v | Androidユーザー/ユーザデバッグのバリアント |
| -d | Kernel DTSの名前 |
| -V | ビルドバージョン |
| -J | ジョブの構築 |

## プラットフォームビルドコマンド {#platform-build-commands}

各Androidセルは、ソーステーブルのbuild/envsetup.sh;ルーンチ(上記の実際のシェルセットアップはソースを使用する)で優先されます。 通常の1コマンド/カーネル/ Uボットの呼び出しは./build.sh -AUCKu、./build.sh -Kおよび./build.sh -Uです。 RK3399はUブートのために./make.sh rk3399を使用します。 CNコマンド・スモーメンタリーテーブルから、RK3588とRK3588S行のアベントを付加。

| チップ | タイプ | リファレンス | ランチターゲット | 完全なビルド | カーネル | Uブート |
| --- | --- | --- | --- | --- | --- | --- |
| RK3588 | EVB(EN追加) | rk3588-evb1-lp4-v10 | rk3588_u ユーザデバッグ | ./build.sh -AUCKu (アレクチュ) | ./build.sh -K | ./build.sh -U |
| RK3588S | タブレット(EN) | タブレット | rk3588s_u ユーザデバッグ | ./build.sh -AUCKu (アレクチュ) | ./build.sh -K | ./build.sh -U |
| RK3562 | 開発ボード | RM3562-evb1-lp4x-v10の特長 | rk3562_u ユーザデバッグ | ./build.sh -AUCKu (アレクチュ) | ./build.sh -K | ./build.sh -U |
| RK3562 | タブレット | プロトタイプ | rk3562_ugo ユーザデバッグ | ./build.sh -AUCKu (アレクチュ) | ./build.sh -K | ./build.sh -U |
| RK3566 | タブレット | プロトタイプ | rk3566_ugo ユーザデバッグ | ./build.sh -AUCKu (アレクチュ) | ./build.sh -K | ./build.sh -U |
| RK3566 | 開発ボード | EVB2-LP4X-V10 | rk3566_u ユーザデバッグ | ./build.sh -AUCKu (アレクチュ) | ./build.sh -K | ./build.sh -U |
| RK3568 | 開発ボード | EVB1-DDR4-V10 | rk3568_u ユーザデバッグ | ./build.sh -AUCKu (アレクチュ) | ./build.sh -K | ./build.sh -U |
| RK3326/RK3326-S | 開発ボード | EVB-V12 | rk3326_u ユーザデバッグ | ./build.sh -AUCKu (アレクチュ) | ./build.sh -K | ./build.sh -U |
| RK3326/RK3326-S | プロトタイプ | タブレット | rk3326_ugo ユーザデバッグ | ./build.sh -AUCKu (アレクチュ) | ./build.sh -K | ./build.sh -U |
| PX30/PX30-S | 開発ボード | ミニEVB | PX30_u ユーザデバッグ | ./build.sh -AUCKu (アレクチュ) | ./build.sh -K | ./build.sh -U |
| RK3399 | 産業EVB | rk3399-evb-ind-lpddr4-v13-android-avb - ルートを取得する » | rk3399_u ユーザデバッグ | ./build.sh -AUCKu (アレクチュ) | ./build.sh -K | ./make.sh rk3399の特長 |
| RK3399 | ショベル | rk3399-sapphire-ショベル-edp-avb | rk3399_u ユーザデバッグ | ./build.sh -AUCKu -d rk3399-sapphire-掘削機-edp-avb | ./build.sh -K -d rk3399-sapphire-掘削機-edp-avb | ./make.sh rk3399の特長 |

## GKIと非GKIビルド {#gki-and-non-gki-builds}

CNは、RK3566/RK3568/RK3562 SDKのデフォルトをGKIとA/Bに表示しています。この段落ではEN名のみがRK3562で、ランチテーブルはGKIがより多くのチップを可能にしています。 GKI を無効化し、自動的に A/B に、BOARD_BUILD_GKI=false を設定。例パッチは以下の通りです。 GKIカーネル/KO 手順は RKDocs/android/Rockchip_Developer_Guide_Android14_GKI_CN.pdf です。

```diff
wlq@sys2206:~/b0_A14_bringup/device/rockchip/rk3562$ git diff
diff --git a/rk3562_u/BoardConfig.mk b/rk3562_u/BoardConfig.mk
index dc9cc50..a6657dd 100644
--- a/rk3562_u/BoardConfig.mk
+++ b/rk3562_u/BoardConfig.mk
@@ -16,7 +16,7 @@
BUILD_WITH_GO_OPT := true
PRODUCT_KERNEL_DTS := rk3562-rk817-tablet-v10
CAMERA_SUPPORT_AUTOFOCUS := true
-BOARD_BUILD_GKI := true
+BOARD_BUILD_GKI := false
include device/rockchip/rk3562/BoardConfig.mk
DEVICE_IS_64BIT_ONLY := true
```

以下は、非GKIのみに適用されます。 Android14 kernel.img/resource.imgはboot.imgの内部にあり、別々にフラッシュされてはならない。 ./build.sh -AKはカーネルとAndroidを再構築します。 フラッシュロックデフboot.img、しかしAndroidを再構築することは遅くなります。 カーネルのみビルドでは、kernel.img/resource.imgを旧バージョンのboot.imgに置き換えます。 RK3562 は Image-rk3562_u/boot.img に点を点在しますが、ソースコードコマンドは Image-rk3562_t/boot.img を使用します。実際のベースイメージ/DTS を確認します。 結果のkernel-6.1/boot.imgを点滅して、誤ったオフセットを回避するparameter.txtをインポートした後に起動します。

```sh
cd kernel-6.1
export PATH=../prebuilts/clang/host/linux-x86/clang-r487747c/bin:$PATH
alias msk='make CROSS_COMPILE=aarch64-linux-gnu- LLVM=1 LLVM_IAS=1'
msk ARCH=arm64 rockchip_defconfig android-14.config rk356x.config && msk ARCH=arm64 BOOT_IMG=../rockdev/Image-rk3562_t/boot.img rk3562-evb1-lp4x-v10.img -j32
```

## ツールと出力ファイルの書き込み {#flashing-tools-and-output-files}

![ソース書き込みツールインターフェイス](/docs/rockchip-android14-sdk/images/flash-tool-en.webp)

ソース書き込みツールインターフェイス - 元のソース図; PDFページ 18 (EN).

Android14 は、DriverAssitant V5.1.1 が必要です。 ソースは、Windows AndroidTool_Release_v3.28とLinux_Upgrade_Tool_v2.30をリストし、ツールの同期を維持することをお勧めします。これらは、現在のリリースを検証していない文書バージョンです。 ビルドは、下の最初のツリーを生成します。 2番目のツリーのサブセットをフラッシュするか、update.imgを完全なパッケージとしてフラッシュします。

```text
RKTools/windows/AndroidTool/AndroidTool_Release_v3.28
RKTools/linux/Linux_Upgrade_Tool/Linux_Upgrade_Tool_v2.30
```

```text
rockdev/Image-rk3562_u/
├── boot-debug.img
├── boot.img
├── config.cfg
├── dtbo.img
├── MiniLoaderAll.bin
├── misc.img
├── parameter.txt
├── pcba_small_misc.img
├── pcba_whole_misc.img
├── recovery.img
├── resource.img
├── super.img
├── uboot.img
├── update.img
└── vbmeta.img
```

```text
rockdev/Image-rk3562_u/
├── boot.img
├── dtbo.img
├── MiniLoaderAll.bin
├── misc.img
├── parameter.txt
├── recovery.img
├── super.img
├── uboot.img
└── vbmeta.img
```

| ファイル | 意味 |
| --- | --- |
| boot.img | ラムディスク、カーネル、DTB |
| boot-debug.img | ユーザファームウェアのルート操作が可能 |
| dtbo.img | デバイスツリーオーバーレイ; DTBOセクションを参照してください |
| config.cfg | 選択された項目を表示するために点滅用具に輸入して下さい |
| MiniLoaderAll.bin | ファーストステージローダー |
| misc.img | 回復ワイプブートの旗;書き込みの後で回復を書き入れて下さい |
| parameter.txt | 参加方法 |
| pcba_small_misc.img | PCBA の旗; 簡単 PCBA モードを書き入れて下さい |
| pcba_whole_misc.img | PCBA の旗; フル PCBA モードを書き入れて下さい |
| recovery.img | 回復ラムディスク、カーネル、DTB |
| super.img | CN:odm/product/vendor/system/system_ext; ENはodm/vendor/systemだけをリストします |
| trust.img | BL31/BL32; 生成またはフラッシュなし RK3566/RK3568 |
| uboot.img | Uボットファームウェア |
| vbmeta.img | AVB 検証メタデータ |
| update.img | フラッシュに必要な画像の完全パッケージ |

Android14 GMS/EDLA認証製品がGKIを使用する必要がある状態のソースは、RKDocs/android/Rockchip_Developer_Guide_Android14_GKI_CN.pdfを参照してください。 ソースの歴史的認証ステートメントです。

## 動的パーティション、高速化およびGSI {#dynamic-partitions-fastbootd-and-gsi}

新しいR-ジェネレーションデバイスは、別の物理システム/ベンダー/odm/product/system_extパーティションを交換し、動的パーティションを使用します。 super.imgをフラッシュします。 外部から個別に論理画像をフラッシュするには、現在のadb/fastbootでfastbootdを使用してください。 SDK のホスト・ツールは RKTools/linux/Linux_adb_fastboot (Linux_x86) および RKTools/windows/adb_fastboot (Windows_x86) です。 速いブームを付けられた表示装置情報; 非動的仕切りはブートローダを代わりに入れます。

```sh
adb reboot fastboot
fastboot flash vendor vendor.img
fastboot flash system system.img
fastboot flash odm odm.img

# Non-dynamic partitions
adb reboot bootloader
```

![fastbootd デバイス画面](/docs/rockchip-android14-sdk/images/fastbootd-en.webp)

クイックブートデバイス画面 - 元のソース図、PDFページ20(EN)。

GSIワークフロー: 必要なら、デバイスをロック解除, クイックブート, フラッシュGSI system.imgプラスファームウェアmisc.img, その後、回復は工場出荷時のリセットを実行します. 解除、フラッシュ、誤った製品削除は、データを破壊することができます。 バックアップを最初にバックアップし、ターゲットを確認します。 AVB 公開鍵をプログラムしたお客様は、その鍵のロック解除文書に従う必要があります。ただし、一般的なコマンドは適用されません。 スペースが不十分である場合、GSI の書き込みの前に、必要に応じてソースは論理製品パーティションを削除します。

```sh
adb reboot bootloader
fastboot oem at-unlock-vboot
fastboot flash misc misc.img
fastboot reboot fastboot
# Optional; deletes the logical product partition
fastboot delete-logical-partition product
fastboot flash system system.img
fastboot reboot
```

DSU(ダイナミックシステムアップデート)は、Rockchipプラットフォームのデフォルトで有効化した別のソース対応GSIメソッドです。 メモリを消費するので、ソースは1GB DDR以上のデバイスに対して助言します。 参照:https://source.android.com/devices/tech/ota/dynamic-system-updates. VTSは、コンパイルされたboot-debug.imgをブートで必要としており、CTS-ON-GSIは使用していません。 試験では、Googleの公式GSIエンディングを-署名で使用しています。

## DTBO {#dtbo}

Android10 +は、デバイスツリーのオーバーレイをサポートしています。 dtbo.imgは、製品間で互換性を向上します。 PRODUCT_DTBO_TEMPLATE を検索/指定し、ノードを追加/変更します。 DTSにはエイリアスやオーバーレイの失敗が含まれている必要があります。 ソースコードのサンプルパスは、 rk388 を 翻訳します。 CN 名 rk3588_u と EN 名 rk3588_t です。 これらのソースの矛盾を保存し、実際の製品テンプレートを選択します。

```text
get_build_var PRODUCT_DTBO_TEMPLATE
# Source example
PRODUCT_DTBO_TEMPLATE := $(LOCAL_PATH)/dt-overlay.in
# CN illustrative path: device/rockchip/rk388/rk3588_u/dt-overlay.in
```

```dts
/dts-v1/;
/plugin/;
&chosen {
bootargs_ext = "androidboot.boot_devices=${_boot_device}";
};
&firmware_android {
vbmeta {
status = "disabled";
};
fstab {
status = "disabled";
};
};
&reboot_mode {
mode-bootloader = <0x5242C309>;
mode-charge = <0x5242C30B>;
mode-fastboot = <0x5242C303>;
mode-loader = <0x5242C301>;
mode-normal = <0x5242C300>;
mode-recovery = <0x5242C303>;
};
```

## fstab および仕切りの変数 {#fstab-and-partition-parameters}

PRODUCT_FSTAB_TEMPLATE を検索/指定し、パーティションマウント、swap_zram またはデータファイルシステムを編集します。 Android14 は、テンプレート/設定から parameter.txt を生成できます。 設定されたテンプレートがなければ、供給された parameter.txt を探します。 生成をバイパスするには、parameter.txt を製品デバイスディレクトリに追加します。たとえば、device/rockchip/rk3326/rk3326_u/parameter.txt です。

```text
get_build_var PRODUCT_FSTAB_TEMPLATE
PRODUCT_FSTAB_TEMPLATE := device/rockchip/common/scripts/fstab_tools/fstab.in
get_build_var PRODUCT_PARAMETER_TEMPLATE
PRODUCT_PARAMETER_TEMPLATE := device/rockchip/common/scripts/parameter_tools/parameter.in
BOARD_SUPER_PARTITION_SIZE := 2688548864
BOARD_DTBOIMG_PARTITION_SIZE := xxxx
BOARD_BOOTIMAGE_PARTITION_SIZE := xxxxx
BOARD_CACHEIMAGE_PARTITION_SIZE := xxxx
```

スタンドアローンパラメータ生成例は以下の通りです。 メジャーバージョンのOTAアップグレードでは、以前のバージョンのparameter.txtをソース指示として保持します。 上記は、審査対象値に置き換える必要があります。

```sh
parameter_tools --input device/rockchip/common/scripts/parameter_tools/parameter.in --firmware-version 14.0 --machine-model rk3326 --manufacturer rockchip --machine rk3326_u --partition-list uboot_a:4096K,trust_a:4M,misc:4M,dtbo_a:4M,vbmeta_a:4M,boot_a:33554432,backup:300M,security:4M,cache:300M,metadata:4096,frp:512K,super:2G --output parameter_new.txt
```

パーティションを追加するには、BOARD_WITH_SPECIAL_PARTITIONS製品BoardConfig.mk(例えばbaseparameter:1M、logo:16M)でRebuildParameter.mkにそれを追加します。

```diff
device/rockchip/rk356x/rk3566_u/BoardConfig.mk
+++ b/BoardConfig.mk
@@ -494,4 +494,11 @@ ifeq ($(strip $(BOARD_TWRP_ENABLE)), true)
+BOARD_WITH_SPECIAL_PARTITIONS := baseparameter:1M
```

```diff
device/rockchip/common/build/rockchip/RebuildParameter.mk
+ifneq ($(strip $(BOARD_WITH_SPECIAL_PARTITIONS)), )
+partition_list := $(partition_list),$(BOARD_WITH_SPECIAL_PARTITIONS)
+endif
```

## 製品のランチターゲットを追加する {#add-a-product-lunch-target}

rk3562_new_u では、makefile と user/userdebug の選択肢を device/rockchip/rk3562/AndroidProducts.mk に追加します。 既存のrk3562_u製品をコピーして、デバイス/ロックチップ/ rk3562/rk3562_new_uを作成します。 rk3562_new_uの新しいディレクトリ内のすべてのrk3562_uの発生を交換します。

```diff
--- a/AndroidProducts.mk
+++ b/AndroidProducts.mk
@@ -17,10 +17,14 @@
PRODUCT_MAKEFILES := \
$(LOCAL_DIR)/rk3562_u/rk3562_u.mk \
+ $(LOCAL_DIR)/rk3562_new_u/rk3562_new_u.mk \
COMMON_LUNCH_CHOICES := \
rk3562_u-userdebug \
rk3562_u-user \
+ rk3562_new_u-userdebug \
+ rk3562_new_u-user \
```

## 製品 DTS の参照 {#product-dts-references}

チップ、PMIC、ハードウェアトポロジーに応じてDTSリファレンスを選択します。 上記SDKサポートテーブルがリストされていないにもかかわらず、この参照テーブルはRK3528が含まれています。参照行は新しいサポートリクエストではありません。 RK3588 シングル PMIC ハードウェア環境設定行は CN では rk3588-evb7-v11 ですが、 EN では rk3588-evb4-lp7-v10 が保持されます。 また、ビルドテーブルには、OMits v13 の下の RK3399 産業 DTS が含まれていることに注意してください。

| SoC | PMIC | タイプ | モデル | DTS |
| --- | --- | --- | --- | --- |
| RK3588 | デュアルPMIC:RK806 ×2 | 開発ボード | RK3588 EVB1 | rk3588-evb1-lp4-v10 |
| RK3588 | 単一 PMIC:RK806+RK860 | 開発ボード | RK3588ハードウェア参照の設計 | CN:rk3588-evb7-v11; EN:rk3588-evb4-lp7-v10 |
| RK3588S | デュアルPMIC:RK806 ×2 | 開発ボード | RK3588S EVB1 | rk3588s-evb1-lp4x-v10の特長 |
| RK3588S | 単一 PMIC:RK806+RK860 | タブレット | タブレットのハードウェア参照の設計 | rk3588s-tablet-v11の特長 |
| RK3588S | デュアルPMIC:RK806 ×2 | タブレット | プロトタイプ | rk3588s-tablet-v10の特長 |
| RK3588 | シングル PMIC:RK860 | ボックスEVB | RK3588_NVR_DEMO1_LP4X | rk3588-nvr-demo-v10-android - アンドロイド |
| RK3566 | RK817 | タブレット | プロトタイプ | rk3566-rk817-tablet(コインランドリー) |
| RK3566 | RK809 | 開発ボード | RK3566 EVB2 | rk3566-evb2-lp4x-v10の特長 |
| RK3566 | ディスクリート | 開発ボード | RK3566箱のデモ | rk3566-box-demo-v10 - デスクトップPC |
| RK3568 | RK809 | 開発ボード | RK3568 EVB1 | rk3568-evb1-ddr4-v10の特長 |
| RK3562 | RK817 | 開発ボード | RK3562 EVB1 | RM3562-evb1-lp4x-v10の特長 |
| RK3562 | RK809 | 開発ボード | RK3562 EVB2 | RM3562-evb2-ddr4-v10の特長 |
| RK3562 | RK817 | タブレット | プロトタイプ | rk3562-rk817-tablet-v10 - コインランドリーサービス |
| RK3528 | ディスクリート | BOX | RK3528 EVB1 | rk3528-evb1-ddr4-v10 - デスクトップ壁紙ダウンロード |
| RK3326 | RK817 | 開発ボード | EVB | rk3326-evb-lp3-v10-avb |
| PX30 | RK809 | 開発ボード | EVB | px30-mini-evb-ddr3-v11-avb の一覧 |
| RK3326 | RK817 | タブレット | プロトタイプ | rk3326-863-lp3-v10-rkisp1 |
| RK3326 | RK809 | AIボイス | EVB | rk3326-evb-ai-va-v12 - デスクトップ壁紙ダウンロード |
| RK3399 | RK808 | 開発ボード | ショベル | rk3399-sapphire-ショベル-edp-avb |
| RK3399 | RK809 | 開発ボード | 産業板 | rk3399-evb-ind-lpddr4-android-avb |

## パッチ通知 {#patch-notifications}

重要なパッチは、https://redmine.rock-chips.com/projects/rockchip_patch/issues. で公開されています。購読するには、Rockchip登録Redmineアカウントを使用してサインインし、マイアカウントを開き、選択したプロジェクトのすべての通知に電子メール通知を設定し、パッチリリースプロジェクトを選択し、保存します。 パッチが公開されたときに通知が登録されたメールに届きます。 サブスクリプションや外部アカウントの変更は、ここで行いません。

![口座開設](/docs/rockchip-android14-sdk/images/redmine-account-en.webp)

口座開設 - 元のソース図、PDFページ26(EN)。

![通知スコープの選択](/docs/rockchip-android14-sdk/images/redmine-notifications-en.webp)

通知スコープ - 元のソース図、PDFページ26(EN)を選択します。

![パッチプロジェクトを選択し、保存](/docs/rockchip-android14-sdk/images/redmine-project-en.webp)

パッチプロジェクトを選択し、保存 - 元のソース図; PDFページ27(EN)。

## ドキュメントと周辺機器のサポート {#documentation-and-peripheral-support}

ソースは、継続的に更新されたDDR / EMMC / NAND FLASH / WIFI / 3G / CAMERAサポートリストにhttps://redmine.rockchip.com.cn/projects/fae/documentsを与えます。 カメラIQツール文書とRKNN Toolkit2 SDKのドキュメントは、以下にあります。 RKDocsツリーは、このSDKで出荷されたドキュメントを記録します。ファイル名/言語のサフィックスはソース識別子であり、この記事を翻訳するために英語の名前のファイルが使用されると主張していません。

```text
external/camera_engine_rkaiq/rkisp2x_tuner/doc/
├── Rockchip_Color_Optimization_Guide_ISP2x_CN_v2.0.0.pdf
├── Rockchip_IQ_Tools_Guide_ISP2x_CN_v2.0.0.pdf
└── Rockchip_Tuning_Guide_ISP21_CN_v2.0.0.pdf
```

```text
hardware/rockchip/rknn-toolkit2/doc/
```

```text
RKDocs/
├── android
│ ├── Android11 异显开发说明.zip
│ ├── audio
│ │ └── Rockchip_Developer_Guide_Android_Multi_Audio_CN.pdf
│ ├── bt
│ │ └── Rockchip_Introduction_Android9.0_BT_Configuration_CN.pdf
│ ├── patches
│ │ └── root
│ │ ├── android11_root.pdf
│ │ └── RootChecker.apk
│ ├── Rockchip_Android14_GKI_Developer_Guide_CN.pdf
│ ├── Rockchip_Android14_SDK_Developer_Guide_CN.pdf
│ ├── Rockchip_Android14_SDK_Developer_Guide_EN.pdf
│ ├── Rockchip_Android_Remote_key_Provisioning_Guide.pdf
│ ├── Rockchip_Developer_Guide_Android11_Optimization_CN.pdf
│ ├── Rockchip_Developer_Guide_Android_AB_System_Upgrading_CN.pdf
│ ├── Rockchip_Developer_Guide_Android_Recovery_CN.pdf
│ ├── Rockchip_Developer_Guide_Android_SELinux(Sepolicy)CN.pdf
│ ├── Rockchip_Developer_Guide_PCBA_Test_Tool_V1.3_CN&EN.pdf
│ ├── Rockchip_Firmware_Upgrade_Failed_Analyze_Method_CN.pdf
│ ├── Rockchip_Introduction_Android_Application_Preinstallation_CN&EN.pdf
│ ├── Rockchip_Introduction_Android_Boot_Video_CN.pdf
│ ├── Rockchip_Introduction_Android_BOX_Display_Framework_Configuration_CN.pdf
│ ├── Rockchip_Introduction_Android_Factory_Reset_Protection_CN&EN.pdf
│ ├── Rockchip_Introduction_Android_Log_System.pdf
│ ├── Rockchip_Introduction_Android_Performance_Mode_CN&EN.pdf
│ ├──Rockchip_Introduction_Android_Power_On_Off_Animation_and_Tone_Customization_CN&EN.pdf
│ ├── Rockchip_Introduction_Android_Samba_CN.pdf
│ ├── Rockchip_Introduction_Android_Widevine_Project_Start_Preparation_CN.pdf
│ ├── Rockchip_Introduction_Box_Media_Application_CN&EN.pdf
│ ├── Rockchip-Parameter-File-Format-Version1.4-CN.pdf
│ ├── Rockchip_User_Guide_Android_GMS_Configuration_CN.pdf
│ ├── Rockchip_User_Guide_Android_GMS_Configuration_EN.pdf
│ ├── Rockchip_User_Guide_Box_FactoryTestTool_V3.0_CN.pdf
│ ├── Rockchip_User_Guide_Dr.G_CN&EN.pdf
│ ├── Rockchip_User_Guide_Magisk_Installation_EN.pdf
│ ├── video
│ │ └── Rockchip_Android_Multimedia_FAQ_CN.pdf
│ └── wifi
│ ├── Rockchip_Introduction_REALTEK_WIFI_Driver_Porting_CN&EN.pdf
│ └── Rockchip_Introduction_WIFI_Configuration_CN&EN.pdf
└── common
├── Audio
│ ├── Rockchip_Developer_Guide_Android_EQ_DRC_CN.pdf
│ ├── Rockchip_Developer_Guide_Android_Multi_Audio_CN.pdf
│ ├──Rockchip_Developer_Guide_Audio_Call_3A_Algorithm_Integration_and_Parameter_Debugging_CN.pdf
│ ├── Rockchip_Developer_Guide_Audio_CN.pdf
│ └── Rockchip_Developer_Guide_RK817_RK809_Codec_CN.pdf
├── camera
│ ├── common
│ │ └── Camera_External_FAQ_v1.0 .pdf
│ ├── HAL1
│ │ ├── README_CN.txt
│ │ ├── README_EN.txt
│ │ ├── RK312x_Camera_User_Manual_v1.4(3288&3368).pdf
│ │ ├── RK_ISP10_Camera_User_Manual_v2.3.pdf
│ │ ├── RKISPV1_Camera_Module_AVL_v1.7.pdf
│ │ ├── Rockchip_Camera_AVL_v2.0_Package_20180515.7z
│ │ ├── Rockchip_Introduction_RKISPV1_Camera_Driver_Debugging_Method_CN.pdf
│ │ ├── Rockchip_Introduction_RKISPV1_Camera_FAQ_CN.pdf
│ │ ├── Rockchip SOFIA 3G-R_PMB8018(x3_C3230RK)Camera_Module_AVL_v1.6_20160226.pdf
│ │ └── Rockchip_Trouble_Shooting_Android_CameraHAL1_CN_EN.pdf
│ ├── HAL3
│ │ ├── camera_engine_rkisp_user_manual_v2.2.pdf
│ │ ├── camera_hal3_user_manual_v2.3.pdf
│ │ ├── README_CN.txt
│ │ ├── RKCIF_Driver_User_Manual_v1.0.pdf
│ │ ├── RKISP1_IQ_Parameters_User_Guide_v1.2.pdf
│ │ ├── RKISP_Driver_User_Manual_v1.3.pdf
│ │ ├── Rockchip_Color_Optimization_Guide_ISP
│ │ │ ├── ISP21
│ │ │ │ └── CN
│ │ │ │ └── Rockchip_Color_Optimization_Guide_ISP21_CN_v2.0.1.pdf
│ │ │ ├── ISP30
│ │ │ │ └── CN
│ │ │ │ └── Rockchip_Color_Optimization_Guide_ISP30_CN_v3.0.0.pdf
│ │ │ └── ISP32-lite
│ │ │ └── CN
│ │ │ └── Rockchip_Color_Optimization_Guide_ISP32_Lite_CN_v3.1.0.pdf
│ │ ├── Rockchip_Development_Guide_3A_ISP
│ │ │ └── ISP30
│ │ │ └── CN
│ │ │ └── Rockchip_Development_Guide_3A_ISP30_v1.1.0.pdf
│ │ ├── Rockchip_Development_Guide_ISP
│ │ │ ├── ISP21
│ │ │ │ └── CN
│ │ │ │ └── Rockchip_Development_Guide_ISP21_CN_v2.1.0.pdf
│ │ │ ├── ISP30
│ │ │ │ └── CN
│ │ │ │ └── Rockchip_Development_Guide_ISP30_CN_v1.2.3.pdf
│ │ │ └── ISP32-lite
│ │ │ └── CN
│ │ │ └── Rockchip_Development_Guide_ISP32_Lite_CN_v1.0.0.pdf
│ │ ├── Rockchip_Driver_Guide_VI
│ │ │ ├── CN
│ │ │ │ └── Rockchip_Driver_Guide_VI_CN_v1.1.4.pdf
│ │ │ └── EN
│ │ │ └── Rockchip_Driver_Guide_VI_EN_v1.0.7.pdf
│ │ ├── Rockchip_IQ_Tools_Guide_ISP
│ │ │ ├── ISP21
│ │ │ │ └── Rockchip_IQ_Tools_Guide_ISP2x_CN_v2.0.3.pdf
│ │ │ ├── ISP30
│ │ │ │ └── Rockchip_IQ_Tools_Guide_ISP21_ISP30_CN_v2.0.4.pdf
│ │ │ └── ISP32-lite
│ │ │ └── CN
│ │ │ └── Rockchip_IQ_Tools_Guide_v2.0.7_CN.pdf
│ │ ├── Rockchip_Trouble_Shooting_CameraHAL3_CN_EN.pdf
│ │ ├── Rockchip_Tuning_Guide_ISP
│ │ │ ├── ISP21
│ │ │ │ └── CN
│ │ │ │ └── Rockchip_Tuning_Guide_ISP21_CN_v2.1.0.pdf
│ │ │ ├── ISP30
│ │ │ │ └── CN
│ │ │ │ └── Rockchip_Tuning_Guide_ISP30_CN_v1.1.0.pdf
│ │ │ └── ISP32-lite
│ │ │ └── CN
│ │ │ └── Rockchip_Tuning_Guide_ISP32-lite_CN_v1.0.0.pdf
│ │ └── USB_UVC_Integrated_Cameras.pdf
│ ├── README.txt
│ └── vehicle
│ └── Rockchip_Android_Fast_Reverse_Image_System_Developer_Guide_CN_V1.0.3.pdf
├── Can
│ ├── Rockchip_Developer_Guide_Can_CN.pdf
│ └── Rockchip_Developer_Guide_CAN_FD_CN.pdf
├── CLK
│ ├── Rockchip_Developer_Guide_Clock_CN.pdf
│ ├── Rockchip_Developer_Guide_Gpio_Output_Clocks_CN.pdf
│ ├── Rockchip_Develop_Guide_Pll_Ssmod_Clock_CN.pdf
│ └── Rockchip_RK3399_Developer_Guide_Clock_CN.pdf
├── CRU
│ ├── Rockchip_Developer_Guide_Linux3.10_Clock_CN.pdf
│ ├── Rockchip_Developer_Guide_Linux4.4_4.19_Clock_CN.pdf
│ ├── Rockchip_Develop_Guide_Pll_Ssmod_Clock_CN.pdf
│ ├── Rockchip_RK3399_Developer_Guide_Clock_CN.pdf
│ └── Rockchip_RK3399_Developer_Guide_Linux4.4_Clock_CN.pdf
├── CRYPTO
│ ├── Rockchip_Developer_Guide_Crypto_HWRNG_CN.pdf
│ └── Rockchip_Developer_Guide_Crypto_HWRNG_EN.pdf
├── DDR
│ ├── DDR_bandwidth_statistics_tool
│ │ ├── rk-msch-probe-for-user-32bit
│ │ ├── rk-msch-probe-for-user-64bit
│ │ └── Rockchip_Introduction_DDR_Bandwidth_Tool_CN.pdf
│ ├── Rockchip-Developer-Guide-DDR-CN.pdf
│ ├── Rockchip-Developer-Guide-DDR-EN.pdf
│ ├── Rockchip-Developer-Guide-DDR-Problem-Solution-CN.pdf
│ ├── Rockchip-Developer-Guide-DDR-Problem-Solution-EN.pdf
│ ├── Rockchip-Developer-Guide-DDR-Verification-Process-CN.pdf
│ ├── Rockchip_Developer_Guide_DDR_Verification_Process_EN.pdf
│ ├── Rockchip_Developer_Guide_HAL_DDR_ECC_CN.pdf
│ └── Rockchip-User-Guide-DDR-DQ-Eye-Tool-CN.pdf
├── debug
│ ├── RK3399-LOG-EXPLANATION.pdf
│ ├── Rockchip_Developer_Guide_DS5_CN.pdf
│ ├── Rockchip_Quick_Start_Linux_Perf.pdf
│ ├── Rockchip_Quick_Start_Linux_Streamline.pdf
│ ├── Rockchip_Quick_Start_Linux_Systrace.pdf
│ ├── Rockchip_RK3399_JTAG_Configuration_CN.pdf
│ └── Rockchip_User_Guide_J-Link_CN.pdf
├── display
│ ├── Rockchip_BT656_TX_AND_BT1120_TX_Developer_Guide_CN.pdf
│ ├── Rockchip_Developer_Guide_Baseparameter_Format_Define_And_Use_CN.pdf
│ ├── Rockchip_Developer_Guide_DRM_Display_Driver_CN.pdf
│ ├── Rockchip_Developer_Guide_DRM_Panel_Porting_CN&EN.pdf
│ ├── Rockchip_Developer_Guide_DRM_Panel_Porting_CN.pdf
│ ├── Rockchip_Developer_Guide_Dual_Display_Rotation_Direction_Debugging_CN.pdf
│ ├── Rockchip_Developer_Guide_HDMI_Based_on_DRM_Framework_CN&EN.pdf
│ ├── Rockchip_Developer_Guide_HDMI-CEC_CN.pdf
│ ├── Rockchip_Developer_Guide_HDMI_CN.pdf
│ ├── Rockchip_Develop_Guide_DRM_Direct_Show_CN.pdf
│ ├── Rockchip_Display_Issues_FAQ_V1.1.pdf
│ ├── Rockchip_DRM_RK628_Porting_Guide_CN.pdf
│ ├── Rockchip FAQ DRM Hardware Composer V1.00-20181213.pdf
│ ├── Rockchip_Introduction_DisplayAdjust_APK_CN.pdf
│ ├── Rockchip_Introduction_DRM_Integration_Helper_CN.pdf
│ ├── Rockchip_RK3588_Developer_Guide_DisplayPort_CN.pdf
│ ├── Rockchip_RK3588_Developer_Guide_MIPI_DSI2_CN.pdf
│ ├── Rockchip_RK3588_Developer_Guide_Vsync_Adjust_CN.pdf
│ ├── Rockchip_RK3588_User_Guide_DP_CN.pdf
│ ├── Rockchip_RK3588_User_Guide_eDP_CN.pdf
│ └── Rockchip_Trouble_Shooting_Graphics
├── DVFS
│ ├── Rockchip_Developer_Guide_CPUFreq_CN.pdf
│ ├── Rockchip_Developer_Guide_CPUFreq_EN.pdf
│ ├── Rockchip_Developer_Guide_Devfreq_CN.pdf
│ ├── Rockchip_Developer_Guide_Devfreq_EN.pdf
│ ├── Rockchip_Developer_Guide_Linux4.4_CPUFreq_CN.pdf
│ └── Rockchip_Developer_Guide_Linux4.4_Devfreq_CN.pdf
├── Ebook
│ ├── Rockchip_RK3566_Introduction_EBOOK_Display_Mode_CN.pdf
│ └── Rockchip_RK3566_Introduction_EBOOK_Sleep_Mode_CN.pdf
├── GMAC
│ ├── Rockchip_Developer_Guide_Ethernet_CN.pdf
│ ├── Rockchip_Developer_Guide_Linux_GMAC_CN.pdf
│ ├── Rockchip_Developer_Guide_Linux_GMAC_Mode_Configuration_CN.pdf
│ ├── Rockchip_Developer_Guide_Linux_GMAC_RGMII_Delayline_CN.pdf
│ └── Rockchip_Developer_Guide_Linux_GMAC_RGMII_Delayline_EN.pdf
├── hdmi-in
│ ├── apk
│ │ ├── HdmiInDemo_based_on_CameraHal1_2020.06.11_v1.2.tar.gz
│ │ └── rkCamera2_based_on_CameraHal3_V1.3.tar.gz
│ ├── Rockchip_Developer_Guide_HDMI_IN_Based_On_CameraHal1_CN.pdf
│ ├── Rockchip_Developer_Guide_HDMI_IN_Based_On_CameraHal3_CN.pdf
│ └── Rockchip_Developer_Guide_HDMI_RX_CN.pdf
├── I2C
│ ├── Rockchip_Developer_Guide_I2C_CN.pdf
│ └── Rockchip_Developer_Guide_I2C_EN.pdf
├── IO-Domain
│ ├── Rockchip_Developer_Guide_Linux_IO_DOMAIN_CN.pdf
│ ├── Rockchip_PX30_Introduction_IO_Power_Domains_Configuration.pdf
│ ├── Rockchip_RK3288_Introduction_IO_Power_Domains_Configuration.pdf
│ ├── Rockchip_RK3326_Introduction_IO_Power_Domains_Configuration.pdf
│ ├── Rockchip_RK3399_Introduction_IO_Power_Domains_Configuration.pdf
│ ├── Rockchip_RK3399Pro_Introduction_IO_Power_Domains_Configuration.pdf
│ └── Rockchip_RK356X_Introduction_IO_Power_Domains_Configuration.pdf
├── IOMMU
│ ├── Rockchip_Developer_Guide_Linux_IOMMU_CN.pdf
│ └── Rockchip_Developer_Guide_Linux_IOMMU_EN.pdf
├── Leds
│ └── Rockchip_Introduction_Leds_GPIO_Configuration_for_Linux4.4_CN.pdf
├── MCU
│ ├── Rockchip_RK3399_Developer_Guide_MCU_CN.pdf
│ └── Rockchip_RK3399_Developer_Guide_MCU_EN.pdf
├── Memory
│ └── Rockchip_Developer_Guide_Linux_CMA_CN.pdf
├── MMC
│ ├── Rockchip_Developer_Guide_SD_Boot_CN.pdf
│ └── Rockchip_Developer_Guide_SDMMC_SDIO_eMMC_CN.pdf
├── mobile-net
│ ├── Rockchip_Introduction_3G_Data_Card_USB_File_Conversion_CN.pdf
│ ├── Rockchip_Introduction_3G_Dongle_Configuration_CN&EN.pdf
│ └── Rockchip_Introduction_4G_Module_Configuration_CN&EN.pdf
├── MPP
│ ├── Rockchip_Developer_Guide_MPP_CN.pdf
│ └── Rockchip_Developer_Guide_MPP_EN.pdf
├── NVM
│ ├── Rockchip_Application_Notes_Storage_CN.pdf
│ ├── Rockchip_Developer_FAQ_Storage_CN.pdf
│ ├── Rockchip_Developer_Guide_OTP_CN.pdf
│ ├── Rockchip_Developer_Guide_OTP_EN.pdf
│ ├── Rockchip_Developer_Guide_SATA_CN.pdf
│ ├── Rockchip_Introduction_Partition_CN.pdf
│ ├── Rockchip_Introduction_Partition_EN.pdf
│ └── Rockchip_RK356X_Developer_Guide_SATA_CN.pdf
├── PCie
│ ├── Rockchip-Developer-Guide-linux4.4-PCIe.pdf
│ ├── Rockchip_Developer_Guide_PCIe_CN.pdf
│ ├── Rockchip_PCIe_Virtualization_Developer_Guide_CN.pdf
│ └── Rockchip_RK3399_Developer_Guide_PCIe_CN.pdf
├── perf
│ ├── perf使用说明.pdf
│ ├── Rockchip_Developer_FAQ_FileSystem_CN.pdf
│ ├── Rockchip_Optimize_Tutorial_Linux_IO_CN.pdf
│ ├── Rockchip_Quick_Start_Linux_Performance_Analyse_CN.pdf
│ └── systrace使用说明.pdf
├── PIN-Ctrl
│ ├── Rockchip_Developer_Guide_Linux_Pinctrl_CN.pdf
│ └── Rockchip_Developer_Guide_Linux_Pinctrl_EN.pdf
├── PMIC
│ ├── Rockchip_Developer_Guide_FreeRTOS_PMIC_CHARGER_POWERKEY_CN.pdf
│ ├── Rockchip_Developer_Guide_Power_Discrete_DCDC_EN.pdf
│ ├── Rockchip_Developer_Guide_RK817_RK809_Fuel_Gauge_CN&EN.pdf
│ ├── Rockchip_RK805_Developer_Guide_CN.pdf
│ ├── Rockchip_RK806_Developer_Guide_CN.pdf
│ ├── Rockchip_RK808_Developer_Guide_CN.pdf
│ ├── Rockchip_RK809_Developer_Guide_CN.pdf
│ ├── Rockchip_RK816_Developer_Guide_CN.pdf
│ ├── Rockchip_RK817_Developer_Guide_CN.pdf
│ ├── Rockchip_RK818_Developer_Guide_CN.pdf
│ ├── Rockchip_RK818_RK816_Developer_Guide_Fuel_Gauge_CN.pdf
│ └── Rockchip_RK818_RK816_Introduction_Fuel_Gauge_Log_CN.pdf
├── power
│ ├── Rockchip_Developer_Guide_Power_Analysis_EN.pdf
│ └── Rockchip_Developer_Guide_Sleep_and_Resume_CN.pdf
├── PWM
│ ├── Rockchip_Developer_Guide_Linux_PWM_CN.pdf
│ ├── Rockchip_Developer_Guide_Linux_PWM_EN.pdf
│ └── Rockchip_Developer_Guide_PWM_IR_CN.pdf
├── RGA
│ ├── Rockchip_Developer_Guide_RGA_CN.pdf
│ ├── Rockchip_Developer_Guide_RGA_EN.pdf
│ ├── Rockchip_FAQ_RGA_CN.pdf
│ └── Rockchip_FAQ_RGA_EN.pdf
├── RK628
│ ├── Rockchip_RK628D_Application_Notes_CN.pdf
│ └── Rockchip_RK628D_For_All_Porting_Guide_CN.pdf
├── RKTools manuals
│ ├── RKIQTool_User_Manual_v1.5-CH.pdf
│ ├── RKIQTool_User_Manual_v1.5-EN.pdf
│ ├── RK_Platform_apache_tomcat_ota_Server_Setup_Introduction.rar
│ ├── Rockchip_Box_Factory_Test_Tool_V2.0.rar
│ ├── Rockchip_Developer_Guide_Linux_Nand_Flash_Open_Source_Solution_CN.pdf
│ ├── Rockchip_Introduction_Image_Upgrading_Failure_Analysis_CN.pdf
│ ├── Rockchip_Introduction_MP_Tool_Upgrading_and_Related_Issues_Debugging_CN.pdf
│ ├── Rockchip_Introduction_REPO_Mirror_Server_Build_and_Management_CN.pdf
│ ├── Rockchip_Introduction_Stresstest_for_VR_CN.pdf
│ ├── Rockchip_Introduction_WNpctool_Write_Tool_CN.pdf
│ ├── Rockchip_User_Guide_Box_Factory_Test_Tool_CN.pdf
│ ├── Rockchip_User_Guide_Keybox_Burning_EN.pdf
│ ├── Rockchip_User_Guide_KeyWrite_CN.pdf
│ ├── Rockchip_User_Guide_MP_Flashing_v1.2_CN.pdf
│ ├── Rockchip_User_Guide_Production_For_Firmware_Download_CN.pdf
│ ├── Rockchip_User_Guide_RKDevInfoWriteTool_CN.pdf
│ ├── Rockchip_User_Guide_RKDevInfoWriteTool_EN.pdf
│ ├── Rockchip_User_Guide_RK_Platform_MP_Upgrading_CN.pdf
│ ├── Rockchip_User_Manual_Android_Development_Tool_CN.pdf
│ ├── Rockchip_User_Manual_RKIQTool_CN.pdf
│ ├── Rockchip_User_Manual_RKIQTool_EN.pdf
│ ├── Rockchip_User_Manual_RKUpgrade_Dll_CN.pdf
│ └── SecureBootTool_UserManual.pdf
├── SARADC
│ ├── Rockchip_Developer_Guide_Linux_SARADC_CN.pdf
│ └── Rockchip_Developer_Guide_Linux_SARADC_EN.pdf
├── security
│ ├── patch
│ │ └── u-boot
│ │ └── 0001-avb-add-embedded-key.patch
│ ├── RK3399_Efuse_Operation_Instructions_V1.00_EN.pdf
│ ├── RK356X_SecurityBoot_And_AVB_instructions_CN.pdf
│ ├── RK356X_SecurityBoot_And_AVB_instructions_EN.pdf
│ ├── RK3588_SecurityBoot_And_AVB_instructions_CN.pdf
│ ├── RK3588_SecurityBoot_And_AVB_instructions_EN.pdf
│ ├── Rockchip_Developer_Guide_Crypto_HWRNG_CN.pdf
│ ├── Rockchip_Developer_Guide_Secure_Boot_Application_Note_EN.pdf
│ ├── Rockchip_Developer_Guide_Secure_Boot_for_UBoot_Next_Dev_CN.pdf
│ ├── Rockchip_Developer_Guide_Secure_Boot_for_UBoot_Next_Dev_EN.pdf
│ ├── Rockchip_Developer_Guide_TEE_SDK_CN.pdf
│ ├── Rockchip_RK3399_User_Guide_SecurityBoot_And_AVB_CN.pdf
│ └── Rockchip Vendor Storage Application Note.pdf
├── Sensors
│ └── Rockchip_Developer_Guide_Sensors_CN.pdf
├── SPI
│ ├── Rockchip_Developer_Guide_Linux_SPI_CN.pdf
│ └── Rockchip_Developer_Guide_Linux_SPI_EN.pdf
├── Thermal
│ ├── Rockchip_Developer_Guide_Thermal_CN.pdf
│ └── Rockchip_Developer_Guide_Thermal_EN.pdf
├── TRUST
│ ├── Rockchip_Developer_Guide_Trust_CN.pdf
│ ├── Rockchip_Developer_Guide_Trust_EN.pdf
│ └── Rockchip_RK3588_Developer_Guide_System_Suspend_CN.pdf
├── Tutorial
│ ├── RK3399-CPUINFO.pdf
│ ├── RK3399-LOG-EXPLANATION.pdf
│ ├── Rockchip_Developer_FAQ_FileSystem_CN.pdf
│ ├── Rockchip_Introduction_Browser_FAQ_CN.pdf
│ └── Rockchip_Trouble_Shooting_Firmware_Upgrade_Issue_CN.pdf
├── UART
│ ├── Rockchip-Developer-Guide-RT-Thread-UART.pdf
│ ├── Rockchip_Developer_Guide_UART_CN.pdf
│ ├── Rockchip_Developer_Guide_UART_EN.pdf
│ └── Rockchip_Developer_Guide_UART_FAQ_CN.pdf
├── u-boot
│ ├── Rockchip-Developer-Guide-Linux-AB-System.pdf
│ ├── Rockchip-Developer-Guide-Uboot-mmc-device-driver-analysis.pdf
│ └── Rockchip_Developer_Guide_UBoot_Nextdev_CN.pdf
├── usb
│ ├── Rockchip_Developer_Guide_Linux_USB_Initialization_Log_Analysis_CN_V1.1.1.pdf
│ ├── Rockchip_Developer_Guide_Linux_USB_Performance_Analysis_CN_V1.1.1.pdf
│ ├── Rockchip_Developer_Guide_Linux_USB_PHY_CN.pdf
│ ├── Rockchip_Developer_Guide_USB_CN.pdf
│ ├── Rockchip_Developer_Guide_USB_EN.pdf
│ ├── Rockchip_Developer_Guide_USB_FFS_Test_Demo_CN.pdf
│ ├── Rockchip_Developer_Guide_USB_FFS_Test_Demo_CN_V1.2.1.pdf
│ ├── Rockchip_Developer_Guide_USB_Gadget_UAC_CN.pdf
│ ├── Rockchip_Developer_Guide_USB_Gadget_UAC_CN_V1.1.1.pdf
│ ├── Rockchip_Developer_Guide_USB_SQ_Test_CN.pdf
│ ├── Rockchip_Introduction_USB_SQ_Tool_CN.pdf
│ ├── Rockchip_RK3399_Developer_Guide_USB_CN.pdf
│ ├── Rockchip_RK356x_Developer_Guide_USB_CN.pdf
│ ├── Rockchip_RK356X_User_Guide_USB_CN.pdf
│ ├── Rockchip_RK3588_Developer_Guide_USB_CN.pdf
│ └── Rockchip_User_Guide_USB_PHY_Tuning_CN.pdf
└── watchdog
├── Rockchip_Developer_Guide_Linux_WDT_CN.pdf
└── Rockchip_Developer_Guide_Linux_WDT_EN.pdf
```

## ストレステスト {#stresstest}

デバイス計算機で、StresTest を開き、システム安定性をチェックするために Enter83991906= を入力します。 モジュールテスト カバー カメラの開閉、キャプチャ、カメラの切替; Bluetooth オン/オフ。 Wi-Fi オン/オフ。 ping/iperf は、既存のテスト済み機能ではなく、計画された追加です。 その他のテストは、飛行機モードのトゲリング、サスペンス/再開、ビデオバーンイン、再起動、工場出荷時のリセットバーンイン、ARM周波数スケーリング、GPU周波数スケーリング、DDR周波数スケーリングをカバーします。 工場出荷時のテストは、ユーザーデータを破壊します。専用のテストデバイスとバックアップを使用します。 これらは、この記事のArmSoMによって実行されるテストではなく、SDKテスト機能が利用可能です。

## PCBAおよび装置テスト {#pcba-and-devicetest}

PCBAは製造の欠陥をすぐに識別します。 リストされた項目はLCD、Wi-Fi、Bluetooth、DDR/EMMC、SDカード、USBのHOST、キーおよびスピーカー/ヘッドフォンのコーデックです。 Wi-Fi、DDR/EMMC および Ethernet は自動です。キー、SD カード、USB のホストおよびコーデックは手動です。 ソースは、前項の不在にもかかわらず、自動グループ内のイーサネットをリストします。 構成の参照:RKDocs/android/Rockchip_Developer_Guide_PCBA_Test_Tool_CN&EN.pdf_V1.1_20171222.pdf。

デバイステストは、完全なアセンブリの後に周辺機器をチェックします。 計算機に Enter000.= を入力します。 生産ラインでは、選択した項目を順次テストCHECKEDを選択します。 マークパスまたは失敗。 赤いアイテムは故障を示します。結果に基づいて修理します。 カスタマイズには、ソースコードのFAEコンタクトを依頼してください。

![デバイステスト選択/結果](/docs/rockchip-android14-sdk/images/devicetest-start-en.webp)

デバイステスト選択/結果 - 元のソース図、PDFページ36(EN)。

## ホストツール {#host-tools}

![Windows の書き込み用具](/docs/rockchip-android14-sdk/images/windows-tool-en.webp)

Windows の書き込み用具-元の源図; PDF ページ 37 (EN)。

| 工具・用途 | ソースパッケージ/ロケーション |
| --- | --- |
| USB ADBと書き込みするドライバ | RKTools/windows/DriverAssitant_v5.1.1.zip |
| ウィンドウズ 書き込み | RKTools/windows/Androidツール/ AndroidTool_Release_v3.28.zip |
| Linux の書き込み | ツール/Linux/Linux_Upgrade_Tool/Linux_Upgrade_Tool_v2.30.zip |
| SDのアップグレード/ブート/PCBA媒体 | RKTools/windows/SDDiskTool_v1.74.zip |
| デバイス識別子を書く; アンインストール/インストール、管理者として実行 | RKTools/windows/RKDevInfoWriteTool-1.3.0.7z |
| DDR接続/コールドソルダーテスト | RKTools/windows/Rockchip_Platform_DDR_Test_Tool_V1.38_Release_Annoucement_CN.7z RKTools/windows/Rockchip_Platform_DDR_Test_Tool_V1.38_Release_Annoucement_EN.7z |
| ヒューズのプログラミング:RK3288W/RK3368/RK3399 | RKTools/windows/efuse_v1.37.rar |
| efuse/OTP ファームウェアの署名 | RKTools/windows/SecureBootTool_v1.94.zip |
| 工場バッチ書き込み | RKTools/windows/FactoryTool-1.72.9.7z |
| 事前ビルドされた userdata パッケージ | RKTools/windows/OemTool_v1.3.rar |
| カメラISPイメージチューニング | 外部/camera_engine_rkaiq/rkisp2x_tuner |

識別子ツールのマニュアル:RKDocs/common/RKTools manuals/Rockchip_User_Guide_RKDevInfoWriteTool_CN.pdf。 efuse/OTP操作は不可逆的である可能性があります:使用前に正確なチップ、キー、プログラミング計画を確認してください。 Linux のヘルプのサンプルは v2.26 からありますが、リストされているパッケージは v2.30 です。 コマンド名/オプションは、ソース typo BlokcLen を含む。 削除、書き込み、ヒューズのアクションが実行されていない。

```text
Linux_Upgrade_Tool_v2.26$ sudo ./upgrade_tool -h
Program Data in /home/wlq/.config/upgrade_tool
---------------------Tool Usage ---------------------
Help: H
Quit: Q
Version: V
Clear Screen: CS
------------------Upgrade Command ------------------
ChooseDevice: CD
ListDevice: LD
SwitchDevice: SD
UpgradeFirmware: UF <Firmware> [-noreset]
UpgradeLoader: UL <Loader> [-noreset]
DownloadImage: DI <-p|-b|-k|-s|-r|-m|-u|-t|-re image>
DownloadBoot: DB <Loader>
EraseFlash: EF <Loader|firmware> [DirectLBA]
PartitionList: PL
WriteSN: SN <serial number>
ReadSN: RSN
----------------Professional Command -----------------
TestDevice: TD
ResetDevice: RD [subcode]
ResetPipe: RP [pipe]
ReadCapability: RCB
ReadFlashID: RID
ReadFlashInfo: RFI
ReadChipInfo: RCI
ReadSector: RS <BeginSec> <SectorLen> [-decode] [File]
WriteSector: WS <BeginSec> <File>
ReadLBA: RL <BeginSec> <SectorLen> [File]
WriteLBA: WL <BeginSec> <File>
EraseLBA: EL <BeginSec> <EraseCount>
EraseBlock: EB <CS> <BeginBlock> <BlokcLen> [--Force]
-------------------------------------------------------
```

## ADB接続とコマンド {#adb-connection-and-commands}

ADB(Android Debug Bridge)は、実際のデバイスやエミュレーターを運営しています。シェルアクセス、ポートマッピング、ファイルアップロード/ダウンロード、APKインストール。 ソースは、クライアントとデバイス/エミュレータとして、サーバーとしてPCを記述します。それは、有線/無線LAN(CNは、明示的に同じLANを言う)とUSB ADB上のネットワークADBを区別します。 USB の指示は、OTG ポート、1 クライアント、1 デバイスに制限されます。これらは、すべての ADB 実装に関する一般的な声明ではなく、文書の環境制限です。 Android を起動し、設定 → 開発者のオプション → コンピューターと USB デバッグに接続し、PC を USB OTG に接続し、 adb シェルを実行し、 adb デバイスを実行します。シリアル番号は接続を確認します。

| 操作 | シンタックス/例 | 意味 |
| --- | --- | --- |
| リストデバイス | adb デバイス | シリアルまたはIP:portおよびstateを返す |
| インストール/インストール | adbは&lt;apk-path&gt;のadbインストール「F:\WishTV\WishTV.apk」adbインストール -r "F:\WishTV\WishTV.apk" | ローカルAPKをインストールします。 -r再インストール |
| アンインストール | adbは&lt;package&gt;のadbアンインストールcom.wishtvをアンインストールします | 完全なパッケージの取り外し |
| APKファイルを削除します | シェル rm &lt;filepath&gt; の adb シェル rm "system/app/WishTV.apk" | 名前付きデバイスファイルを削除します。例 |
| デバイスシェル | adb シェル | デバイス/エミュレータコマンドラインを入力 |
| 投稿ナビゲーション | adb push &lt;local-path&gt; &lt;remote-path&gt; adb push "F:\WishTV\WishTV.apk" "system/app" | ローカルファイル/フォルダをデバイスにコピーします。エンオムツのシンタックス・オペランド |
| 資料ダウンロード | ライブラリは、&lt;remote-path&gt; &lt;local-path&gt;のadbプルシステム/アプリ/連絡先.apk F:\ | デバイスファイルをコピー/フォルダをPCにコピーする |
| バグ報告 | バグ報告 | ダンプsys、ダンプステート、ログカットが含まれています |
| システム特性 | adbシェル getprop | デバイスシステム情報をチェック |

PDF コマンドの Typographic 引用/ダッシュは、ASCII 引用符とハイフンに正規化されます。 ルート/システムが実際のファームウェアの許可に依存します。例は権限を付与したり、書き込み可能なシステムパーティションを約束しません。

## ログカット {#logcat}

Android は、ソフトウェア/システムデバッグ情報をバッファに記録します。ログカットは表示します。 大きい出力はフィルターを要求します。 シンタックス:[adb] ログカット [<option>] [<filter-spec>.... adb シェルを実行し、logcat を実行します。 ※:Wは警告や高値を示しています。 アクティビティマネージャー:I MyApp:D *:S は、他のタグをサイレンシングしながら、ActivityManager 情報またはハイアと MyApp のデバッグまたはハイアを維持します。 PDF は、これらのタグを除外するように正しく記述します。 コマンド自体が保存され、その実際のフィルタは明確に意味します。 WishTV:* *:S または -s WishTV は WishTV に制限します; WishTV:I *:S は情報しきい値を使用しており、唯一の正確な優先順位ではありません。

```sh
adb shell
logcat
logcat *:W
logcat ActivityManager:I MyApp:D *:S
logcat WishTV:* *:S
logcat -s WishTV
logcat WishTV:I *:S
```

## 記憶スナップショットの確率 {#procrank-memory-snapshots}

プロセスメモリを検査するために、デバイスシェルで実行されるプロクランク。 USSはプロセスに専念し、それが死ぬとき、再宣言されます。 VSS/RSSには共有ライブラリが含まれているため、ソースは単一のプロセスの所有権のために単独で使用することに対して注意します。 PSSの配列は、比例してメモリを共有しました。 su でルートを取得すると、procrank の前に su でルートを取得します。 デフォルトソートはPSSです。 -vはVSSの降下をソートします。

| メトリック | 意味 |
| --- | --- |
| VSS | 仮想セットサイズ、共有ライブラリを含む仮想割り当て |
| RSS | 住民票のセットサイズ、共有ライブラリを含む住民体メモリ |
| PSS | 比例したセットのサイズ、比例した割り当てられた共有記憶 |
| USS | ユニークなセットサイズ、共有ライブラリを除く排他的な物理的なメモリ |

| 選択オプション | 意味 |
| --- | --- |
| -v | VSS |
| -r | RSS |
| -p | PSS |
| -u | USS |
| -R | 逆昇降/降下ソート |
| -w | ワーキングセットの統計量のみ |
| -W | 作業セットの統計をリセット |
| -h | おすすめ |

```sh
su
procrank [ -W ] [ -v | -r | -p | -u | -h ]
procrank
procrank -v
procrank | grep [cmdline | PID]
procrank | grep "com.android.systemui"
procrank | grep 3396
```

cmdline はアプリケーション名です。PID はプロセス識別子です。 可能なリークを調べるために、繰り返しプロセスをスナップショットし、時間をかけてUSSを比較します。 ADBを接続した後、このスクリプトで./test.shを実行します。 傾向は、漏れの証拠ではなく、診断証拠です。

```sh
#!/bin/bash
while true;do
    adb shell procrank | grep "com.android.systemui"
    sleep 1
done
```

## ダンプシス {#dumpsys}

Dumpsysは、デバイスシェルで実行し、Android Binderサービスを報告します。 ServiceManager に既に登録されているサービスのみをプリントし、そのダンプの実装が存在する場合にのみ印刷します。 -help for help を使って、-l をサービスリスト、ダンプのフル ケース センシティブ サービス名、サポートされるアプリケーション名を指定します。

```sh
dumpsys -help
dumpsys -l
dumpsys [servicename]
dumpsys SurfaceFlinger
dumpsys [servicename] [application-name]
dumpsys meminfo com.android.systemui
```

## ログとFIQの最終ログ {#last-logs-and-fiq}

以下に2つの ramoops DTS ノードを追加します。 /sys/fs/pstore のインスペクト: dmesg-ramoops-0 は、最後のカーネルパニックを保存します。 pmsg-ramoops-0 は、以前の Android/userspace ログを保持します。 ftrace-ramoops-0 レコード機能トレース。 console-ramoops-0 は、デフォルトのログレベルの境界を超えるメッセージを保持する前のブートカーネルログです。 logcat -L を使用して、remsg を抽出/パースします。

```dts
ramoops_mem: ramoops_mem {
reg = <0x0 0x110000 0x0 0xf0000>;
reg-names = "ramoops_mem";
};
ramoops {
compatible = "ramoops";
record-size = <0x0 0x20000>;
console-size = <0x0 0x80000>;
ftrace-size = <0x0 0x00000>;
pmsg-size = <0x0 0x50000>;
memory-region = <&ramoops_mem>;
};
```

```sh
cd /sys/fs/pstore
ls
cat dmesg-ramoops-0
cat console-ramoops-0
logcat -L
cat ftrace-ramoops-0
```

デバイスがクラッシュしたり、ハングしたりすると、シリアルコンソールにfiqを入力し、システムの状態を調べ、コマンドのヘルプを行います。 デバイスの状態を再起動/リセットします。 意図的に使用してください。

```text
127|console:/ $ fiq
debug> help
FIQ Debugger commands:
pc PC status
regs Register dump
allregs Extended Register dump
bt Stack trace
reboot [<c>] Reboot with command <c>
reset [<c>] Hard reset with command <c>
irqs Interupt status
kmsg Kernel log
version Kernel version
sleep Allow sleep while in FIQ
nosleep Disable sleep while in FIQ
console Switch terminal to console
cpu Current CPU
cpu <number> Switch to CPU<number>
ps Process list
sysrq sysrq options
sysrq <param> Execute sysrq with <param>
```

## よくある質問:バージョンと同期 {#faq-versions-and-synchronization}

Android14.0 は、カーネル6.1 と U-Boot next-dev を使用します。 SDK ソースは AOSP と RK の変更を組み合わせます。 RK リポジトリは、.repo/manifests/include の AOSP デフォルトで .repo/manifests/default.xml で記述されています。 RK プロジェクト リビジョンと AOSP のデフォルトリビジョンとレポートの両方を読んでください。 ソース例は android-14.0-mid-rkr1 と android-14.0.0_r11 です。 リポジトリの git タグはリリースタグをリストし、android-14.0-mid-rkrxx を増分します。 たとえば「latest RKR1」は、現在の主張ではなく、歴史です。

```text
vim .repo/manifests/include/rk_checkout_from_aosp.xml
<project groups="pdk" name="platform/build" path="build/make" remote="rk" revision="refs/tags/android-14.0-mid-rkr1">
vim .repo/manifests/default.xml
<default revision="refs/tags/android-14.0.0_r11"...>
# In kernel-6.1
git tag
# example result: android-14.0-mid-rkr1
```

完全性をチェックするには、ピン留めされたローカルマニフェストをエクスポートし、対応するリリースコミットを.repo/manifests/commit/で比較します。 CNはRKR1を導入し、ENはRKR6を導入していますが、ファイル名はrkr1で、RKR6という参照を後述しています。 この不一致は保存されます: 実際の意図したリリースを比較します。, 混合ラベルではありません.

```sh
.repo/repo/repo manifest -r -o release_manifest_rkr1_local.xml
# Compare with .repo/manifests/commit/commit_release_rkr1.xml
```

## ブートロゴと64ビットのみビルド {#boot-logos-and-64-bit-only-builds}

U-Bootとカーネルロゴは、起動時に最初の/秒の画像です。カーネル-6.1/logo.bmpとlogo_kernel.bmp。 同じ名前の BMP と再ビルドカーネルで置換します。boot.img にパッケージ化されます。 ソースは、BMPのアンダー8MB、8/16/24/32ビットをサポートしています。 Android14 GMS/EDLA 製品は 64 ビットのみで、メモリ使用量を削減する必要があります。 rk3562_ugo BoardConfig.mk の例は次のとおりです。

```diff
diff --git a/rk3562_ugo/BoardConfig.mk b/rk3562_ugo/BoardConfig.mk
index c06433e..dc9cc50 100644
--- a/rk3562_ugo/BoardConfig.mk
+++ b/rk3562_ugo/BoardConfig.mk
@@ -18,3 +18,11 @@ PRODUCT_KERNEL_DTS := rk3562-rk817-tablet-v10
CAMERA_SUPPORT_AUTOFOCUS := true
BOARD_BUILD_GKI := true
include device/rockchip/rk3562/BoardConfig.mk
+
+DEVICE_IS_64BIT_ONLY := true
+
+TARGET_2ND_ARCH :=
+TARGET_2ND_ARCH_VARIANT :=
+TARGET_2ND_CPU_ABI :=
+TARGET_2ND_CPU_ABI2 :=
+TARGET_2ND_CPU_VARIANT :=
```

## 充満および充満映像 {#charging-and-charging-pictures}

DTSでシャットダウン充電と低バッテリープレチャージを設定。 uboot-charge-onとAndroid-charge-onは相互に排他的です。 uboot-low-power-voltageは、プレチャージ後に起動する閾値です。 スクリーンオン電圧は、ディスプレイオンのしきい値です。 製品のための値を選択します。 同じ名前/same-format ファイルに BMP を充電する置換を行います。 充電が有効であるが、画像が不在の場合、resource.imgにパックし、boot.imgとフラッシュrockdev/boot.imgを再パックします。 ソースはカーネル-6.1 とカーネルディレクトリと ./mkiamge.sh をミックスします。 ソースの欠陥として保持されるので、実行前に実際のパス/スクリプト名を確認してください。

```dts
charge-animation {
compatible = "rockchip,uboot-charge";
rockchip,uboot-charge-on = <1>;
rockchip,android-charge-on = <0>;
rockchip,uboot-low-power-voltage = <3400>;
rockchip,screen-on-voltage = <3500>;
status = "okay";
};
```

```text
u-boot/tools/images/
├── battery_0.bmp
├── battery_1.bmp
├── battery_2.bmp
├── battery_3.bmp
├── battery_4.bmp
├── battery_5.bmp
└── battery_fail.bmp
```

```sh
cd u-boot
./scripts/pack_resource.sh ../kernel-6.1/resource.img
cp resource.img ../kernel/resource.img
# Source spelling, executed from Android root:
./mkiamge.sh
```

## HDMI入力、モデム、Wi-Fi、回転 {#hdmi-input-modem-wi-fi-and-rotation}

HDMI IN と RM3104G はデフォルトで無効になっています。対応する BoardConfig の設定を有効にします。 Wi-Fi のデフォルトでは、睡眠中に接続されている状態が残ります。 接続を解除するには、def_wifi_sleep_policy のソースで 2 から 0 に rk3566_rgo オーバーレイを変更します。persist.wifi.sleep.delay.ms はシャットダウンを遅らせ、デフォルト15 分;0 は画面オフ直後に Wi-Fi を無効にします。 rgoパスは、Android14ターゲットではなく、歴史的なソースターゲットです。

```make
# device/rockchip/rk3588/BoardConfig.mk
BOARD_HDMI_IN_SUPPORT := true
# device/rockchip/common/BoardConfig.mk
BOARD_HAS_RK_4G_MODEM ?= true
```

```diff
--- a/rk3566_rgo/overlay/frameworks/base/packages/SettingsProvider/res/values/defaults.xml
+++ b/rk3566_rgo/overlay/frameworks/base/packages/SettingsProvider/res/values/defaults.xml
@@ -24,5 +24,5 @@
You can configure persist.wifi.sleep.delay.ms to delay closing wifi.
The default is 15 minutes, 0 means that the wifi is turned off
immediately after the screen is off. -->
- <integer name="def_wifi_sleep_policy">2</integer>
+ <integer name="def_wifi_sleep_policy">0</integer>
</resources>
```

回復回転はサポート0/90/180/270°のデフォルト0を支えます。 device/rockchip/common/BoardConfig.mkでは、それぞれROTATION_NONE/ROTATION_RIGHT/ROTATION_DOWN/ROTATION_LEFTを使用します。 SurfaceFlinger の表示オリエンテーションは 0/90/180/270 も受け入れます。

```make
TARGET_RECOVERY_DEFAULT_ROTATION ?= ROTATION_NONE
SF_PRIMARY_DISPLAY_ORIENTATION ?= 0
```

## AOSPリモートミラー {#aosp-remote-mirrors}

リポジトリの初期化やベースアーカイブのアンパックを解除した後、.repo/manifests/remote.xml でアオスプフェッチ URL を変更して、適切なダウンロード速度を改善します。 Tsinghua は、ソースの国内例である Google は海外の例です。 元の値は fetch="./" の見直し="https://10.10.10.29". PDF は、<リモート> と末尾のセミコロンを記述します。下の XML はこれらのフォーマット欠陥を削除します。 利用状況や許可は別途確認が必要です。

```xml
<remote name="aosp" fetch="./" review="https://10.10.10.29" />
<!-- Alternative A -->
<remote name="aosp" fetch="https://aosp.tuna.tsinghua.edu.cn" />
<!-- Alternative B -->
<remote name="aosp" fetch="https://android.googlesource.com" />
```

## データ性能とEXT4 {#data-performance-and-ext4}

ソースは、予期しない電力損失がデータを破損することができるので、バッテリーを消費することなく、バッテリー駆動製品にfsync_mode = Nobarrierをお勧めします。 バッテリーは、すべての電源損失リスクを除去しません。実際の電力設計とバックアップを検証します。 fstab.in と fstab_go.in のパッチは両方保持されます。 後者は、resgid=1065i、明らかなソースtypo: 盲目的にそれを適用しません。 PDF ラインのラップは再結合されますが、その文字は保持され、フラグが付けられます。

```diff
cd device/rockchip/common
diff --git a/scripts/fstab_tools/fstab.in b/scripts/fstab_tools/fstab.in
index 2ec6c265..c890cc84 100755
--- a/scripts/fstab_tools/fstab.in
+++ b/scripts/fstab_tools/fstab.in
@@ -23,6 +23,6 @@ ${_block_prefix}odm /odm ext4 ro,barrier=1 ${_flags},first_stage_mount
# For sdmmc
/devices/platform/${_sdmmc_device}/mmc_host* auto auto defaults voldmanaged=sdcard1:auto
# Full disk encryption has less effect on rk3326, so default to enable this.
-/dev/block/by-name/userdata /data f2fs noatime,nosuid,nodev,discard,reserve_root=32768,resgid=1065 latemount,wait,check,fileencryption=aes-256-xts:aes-256-cts:v2+inlinecrypt_optimized,keydirectory=/metadata/vold/metadata_encryption,quota,formattable,reservedsize=128M,checkpoint=fs
+/dev/block/by-name/userdata /data f2fs noatime,nosuid,nodev,discard,reserve_root=32768,resgid=1065,fsync_mode=nobarrier latemount,wait,check,fileencryption=aes-256-xts:aes-256-cts:v2+inlinecrypt_optimized,keydirectory=/metadata/vold/metadata_encryption,quota,formattable,reservedsize=128M,checkpoint=fs
# for ext4
#/dev/block/by-name/userdata /data ext4 discard,noatime,nosuid,nodev,noauto_da_alloc,data=ordered,user_xattr,barrier=1 latemount,wait,formattable,check,fileencryption=software,quota,reservedsize=128M,checkpoint=block
diff --git a/scripts/fstab_tools/fstab_go.in b/scripts/fstab_tools/fstab_go.in
index 582557f2..05c7653c 100755
--- a/scripts/fstab_tools/fstab_go.in
+++ b/scripts/fstab_tools/fstab_go.in
@@ -17,6 +17,6 @@ ${_block_prefix}odm /odm ext4 ro,barrier=1 ${_flags},first_stage_mount
# For sdmmc
/devices/platform/${_sdmmc_device}/mmc_host* auto auto defaults voldmanaged=sdcard1:auto
# Full disk encryption has less effect on rk3326, so default to enable this.
-/dev/block/by-name/userdata /data f2fs noatime,nosuid,nodev,discard,reserve_root=32768,resgid=1065 latemount,wait,check,fileencryption=aes-256-xts:aes-256-cts:v2+inlinecrypt_optimized,keydirectory=/metadata/vold/metadata_encryption,quota,formattable,reservedsize=128M,checkpoint=fs
+/dev/block/by-name/userdata /data f2fs noatime,nosuid,nodev,discard,reserve_root=32768,resgid=1065i,fsync_mode=nobarrier latemount,wait,check,fileencryption=aes-256-xts:aes-256-cts:v2+inlinecrypt_optimized,keydirectory=/metadata/vold/metadata_encryption,quota,formattable,reservedsize=128M,checkpoint=fs
# for ext4
#/dev/block/by-name/userdata /data ext4 discard,noatime,nosuid,nodev,noauto_da_alloc,data=ordered,user_xattr,barrier=1 latemount,wait,formattable,check,fileencryption=software,quota,reservedsize=128M,checkpoint=block
```

f2fs へのデータのデフォルト。 ソースは、電池レス製品用のEXT4を提案し、異常な出力損失の確率を低下させない、免疫を保証するものではありません。 そのrk3566_rの例は、Androidのfstabテンプレートとrecovery.fstabの両方を変更します。 ファイルシステム変換は、再フォーマットを必要とするので、バックアップして移行を計画することができます。 ソースコードに既に不完全であるfirst_stage_の差分文は終了します。欠落テキストを発明しないでください。

```diff
device/rockchip/common$ git diff
diff --git a/scripts/fstab_tools/fstab.in b/scripts/fstab_tools/fstab.in
index 6e78b00..a658332 100755
--- a/scripts/fstab_tools/fstab.in
+++ b/scripts/fstab_tools/fstab.in
@@ -20,6 +20,6 @@ ${_block_prefix}system_ext /system_ext ext4 ro,barrier=1 ${_flags},first_stage_
# For sdmmc
/devices/platform/${_sdmmc_device}/mmc_host* auto auto defaults voldmanaged=sdcard1:auto
# Full disk encryption has less effect on rk3326, so default to enable this.
-/dev/block/by-name/userdata /data f2fs noatime,nosuid,nodev,discard,reserve_root=32768,resgid=1065 latemount,wait,check,fileencryption=aes-256-xts:aes-256-cts:v2+inlinecrypt_optimized,quota,formattable,reservedsize=128M,checkpoint=fs
+#/dev/block/by-name/userdata /data f2fs noatime,nosuid,nodev,discard,reserve_root=32768,resgid=1065 latemount,wait,check,fileencryption=aes-256-xts:aes-256-cts:v2+inlinecrypt_optimized,quota,formattable,reservedsize=128M,checkpoint=fs
# for ext4
-#/dev/block/by-name/userdata /data ext4 discard,noatime,nosuid,nodev,noauto_da_alloc,data=ordered,user_xattr,barrier=1 latemount,wait,formattable,check,fileencryption=software,quota,reservedsize=128M,checkpoint=block
+/dev/block/by-name/userdata /data ext4 discard,noatime,nosuid,nodev,noauto_da_alloc,data=ordered,user_xattr,barrier=1 latemount,wait,formattable,check,fileencryption=software,quota,reservedsize=128M,checkpoint=block
device/rockchip/rk356x$ git diff
diff --git a/rk3566_r/recovery.fstab b/rk3566_r/recovery.fstab
index 7532217..cf789ac 100755
--- a/rk3566_r/recovery.fstab
+++ b/rk3566_r/recovery.fstab
@@ -7,7 +7,7 @@
/dev/block/by-name/odm /odm ext4 defaults defaults
/dev/block/by-name/cache /cache ext4 defaults defaults
/dev/block/by-name/metadata /metadata ext4 defaults defaults
-/dev/block/by-name/userdata /data f2fs defaults defaults
+/dev/block/by-name/userdata /data ext4 defaults defaults
/dev/block/by-name/cust /cust ext4 defaults defaults
/dev/block/by-name/custom /custom ext4 defaults defaults
/dev/block/by-name/radical_update /radical_update ext4 defaults defaults
```

## アニメーション、アプリのパフォーマンス、GPU診断 {#animation-app-performance-and-gpu-diagnosis}

ブート/シャットダウンアニメーションとトーンについては、RKDocs/android/Rockchip_Introduction_Android_Power_On_Off_Animation_and_Tone_Customization_CN&EN.pdfを参照してください。 パフォーマンスモードパッケージはdevice/rockchip/rk3xxx/package_performance.xmlで行きます。 Aaptダンプバッギング(file_path.apk)で名前を取得してください。 mode1はアクセラレーションを有効にします。0は無効にします。ファイルはファームウェアにパッケージされています。 オリジナルのAntutuのスニペットは、標準のXML間隔/バックスラッシュと重複フルパッケージの行が含まれています。トレーサビリティのために保持され、準備が整ったXMLファイルではありません。 初期のGPUトラブルシューティングでは、RKDocs/android/Rockchip_User_Guide_Dr.G_CN&EN.pdfZを参照してください。

```text
< app package="com.antutu.ABenchMark"mode="1"/>
< app package="com.antutu.benchmark.full"mode="1"\/>
< app package="com.antutu.benchmark.full"mode="1"\/>
```

## OTP/Fuse およびプログラムされた状態 {#otpefuse-and-programmed-status}

| タイプ | ソースチップリスト |
| --- | --- |
| OTP | RK3326, PX30, RK3566, RK3568, RK3588 |
| EFUSE | RK3288, RK3368, RK3399 |

更に、OTP の RK3568S をリストします。CN は行いません。 別のチップに静かに変更するのではなく、無声なソースの矛盾として文字通り保存してください。 ファームウェアの署名/プログラミングの参照:RKDocs/common/security/Rockchip-Secure-Boot-Application-Note-V1.9.pdf。 カーネルの cmdline fuse.programmed は、ステータス 1 は、セキュア・ブート・サインされたファームウェアとプログラムされたハードウェアを意味します。0 は、署名されたファームウェアが、非プログラミングのハードウェアを意味します。 不在の場合、ファームウェアが未署名(Miniloaderがパスしない)、またはMiniloaderが古い場合があります。 ハードウェアがプログラムされていないことを証明しないだけでは、

## SELinuxと起動一貫性警告 {#selinux-and-startup-consistency-warning}

BOARD_SELINUX_ENFORCING=false は、強制的に無効にします。true は有効です。 強制的な防御は保護を弱め、生産のデフォルト勧告ではありません。 ソースの起動 “内部問題” 警告には、システム/ブート/ベンダーの指紋を誤った、またはIO-デバッグ設定の2つの原因が記載されています。 ドキュメントの通常のカーネルビルドを使用して、IO-debug の設定を不要なときに削除します。 ソースはIOデバッグプロジェクトへの警告を隠すパッチも与えます。これは矛盾するファームウェアを修正しません。 作業パッチではなく、ソース欠陥としてのみ保存される(0&&&...)がJavaを無効化し、Javaの式は Java の動作環境に制限されます。 根本的な不一致を修正し、任意のデバッグのみの変更を見直します。

```diff
device/rockchip/common$
--- a/BoardConfig.mk
+++ b/BoardConfig.mk
@@ -67,7 +67,7 @@ endif
# Enable android verified boot 2.0
BOARD_AVB_ENABLE ?= false
-BOARD_SELINUX_ENFORCING ?= false
+BOARD_SELINUX_ENFORCING ?= true
```

```diff
diff --git a/services/core/java/com/android/server/wm/ActivityTaskManagerService.java b/services/core/java/com/android/server/wm/ActivityTaskManagerService.java
index 595c340..d4e495a 100644
--- a/services/core/java/com/android/server/wm/ActivityTaskManagerService.java
+++ b/services/core/java/com/android/server/wm/ActivityTaskManagerService.java
@@ -6555,7 +6555,7 @@ public class ActivityTaskManagerService extends
IActivityTaskManager.Stub {
} catch (RemoteException e) {
}
- if (!Build.isBuildConsistent()) {
+ if (0 && !Build.isBuildConsistent()) {
Slog.e(TAG, "Build fingerprint is not consistent, warning user");
mUiHandler.post(() -> {
if (mShowDialogs) {
```

## イーサネット設定、AVB、IOデバッグ {#ethernet-settings-avb-and-io-debugging}

デフォルトでは、Ethernetの設定は非公開です。以下にBOARD_HS_ETHERNET=trueを追加します。 AVB/security-boot 手順:RKDocs/common/security/RK356X_SecurityBoot_And_AVB_instructions_CN.pdf. IO は DEVMEM に依存します。デフォルトでは無効になっています。 制御されたデバッグビルドでは、mkcombinedroot/configs/android-14.config または android-14-go.config から「# CONFIG_DEVMEM は設定されていません。 Android ビルドでは、カーネル/configs のパッチも必要です。 物理的な記憶アクセスを直接的に弱める。生産に不明確に有効にしない。

```diff
--- a/BoardConfig.mk
+++ b/BoardConfig.mk
@@ -146,3 +146,6 @@ endif
ifeq ($(strip $(BOARD_USES_AB_IMAGE)), true)
DEVICE_MANIFEST_FILE := device/rockchip/$(TARGET_BOARD_PLATFORM)/manifest_ab.xml
endif
+# for ethernet
+BOARD_HS_ETHERNET := true
```

```diff
cd rk3562_Android14.0/kernel/configs
diff --git a/android-6.1/android-base.config b/android-6.1/android-base.config
index 5de76f0..6dcdf86 100644
--- a/android-6.1/android-base.config
+++ b/android-6.1/android-base.config
@@ -2,7 +2,6 @@
# CONFIG_ANDROID_LOW_MEMORY_KILLER is not set
# CONFIG_ANDROID_PARANOID_NETWORK is not set
# CONFIG_BPFILTER is not set
-# CONFIG_DEVMEM is not set
# CONFIG_FHANDLE is not set
# CONFIG_FW_CACHE is not set
# CONFIG_IP6_NF_NAT is not set
wlq@sys2206:~/rk3562_Android14.0/kernel/configs$ git diff
diff --git a/u/android-6.1/android-base.config b/u/android-6.1/android-base.config
index 29b9e98..c1b21cf 100644
--- a/u/android-6.1/android-base.config
+++ b/u/android-6.1/android-base.config
@@ -2,7 +2,6 @@
# CONFIG_ANDROID_LOW_MEMORY_KILLER is not set
# CONFIG_ANDROID_PARANOID_NETWORK is not set
# CONFIG_BPFILTER is not set
-# CONFIG_DEVMEM is not set
# CONFIG_FHANDLE is not set
# CONFIG_FW_CACHE is not set
# CONFIG_IP6_NF_NAT is not set
```

## SN、LZ4および付加的な特徴 {#sn-lz4-and-additional-features}

SNは、文字で始まり、ほとんどの14バイトでなければならない。 カーネルビルドの LZ4 エラーは、ホスト LZ4 が古いことを意味することができます。 ソースは必須1.8.3+ です。 lz4 -v をチェックします。 アンドロイドビルドバイナリで上書き/usr/bin/lz4を提案します。これにより、システム管理ツールが変更されるため、コンパイル性を見直し、適用する前に回復オプションを保存します。 ソースバージョンの出力は「コンソールから読み込む影響」とも言います。

![LZ4ビルドエラー](/docs/rockchip-android14-sdk/images/lz4-error-en.webp)

LZ4ビルドエラー - 元のソース図; PDFページ56(EN)。

```text
wlq@ubuntu:~$ lz4 -v
*** LZ4 command line interface 64-bits v1.8.3, by Yann Collet ***
refusing to read from a console
```

```sh
sudo cp out/host/linux-x86/bin/lz4 /usr/bin/lz4
```

| 特徴 | リファレンス |
| --- | --- |
| 佐波市 | RKDocs/android/Rockchip_Introduction_Android_Samba_CN.pdf |
| NFS ブート | RKDocs/android/patches/customized_functions/nfs_boot_patch_v1.1.0.zip |
| 独立した表示/接触 | RKDocs/android/patches/customized_functions/Android11异显开发说明.zip |
| 独立した表示可聴周波 | RKDocs/android/patches/customized_functions/Dual_Audio_v1.0.zip |

RK3528 DDR4BIT PCBの積込み機の例は、以下の4BITの変種にFlashDataだけを変更します。 プレゼンスは、RK3528をSDK対応チップテーブルに付け加えません。

```diff
diff --git a/RKBOOT/RK3528MINIALL.ini b/RKBOOT/RK3528MINIALL.ini
index a7e3779..6a952cf 100644
--- a/RKBOOT/RK3528MINIALL.ini
+++ b/RKBOOT/RK3528MINIALL.ini
@@ -14,7 +14,7 @@ Path1=bin/rk35/rk3528_usbplug_v1.03.bin
NUM=2
LOADER1=FlashData
LOADER2=FlashBoot
-FlashData=bin/rk35/rk3528_ddr_1056MHz_v1.05.bin
+FlashData=bin/rk35/rk3528_ddr_1056MHz_4BIT_PCB_v1.05.bin
```

## 付録A:歴史的ビルド環境 {#appendix-a-historical-build-environment}

旧AOSP環境ガイドからこの付録を再現し、中国語PDFでも英語のままに。 Ubuntu14.04/15.04、JDK8およびMacステートメントは、Android14ホストの要件を検証していない歴史上です。 GKIガイドは別途Ubuntu20.04 +が必要です。 旧パッケージの指示を現在のインストール勧告として扱うべきではありません。 ソースは、WindowsではなくLinuxやMac OSと、レビュー/更新ワークフローの「パッチの命」を参照していると述べています。 ドルサインは、コマンドからプロンプトを区別します。ウェブ「クリックしてコピー」/トリプルクリックの指示は、この記事の特徴ではなく、ソースUIガイダンスをコピーしています。

環境要件が依存しているため、最初にソースブランチを選択します。 「ビルド番号」は枝のリストです。 ソースのマスターダウンロードはブランチ仕様を省略します。 Linux の指示は、Ubuntu LTS14.04 および Debian テストですべてのブランチ/マスターおよび歴史的社内テストに applicability を主張します。他のディストリビューションは、ツールを提供することができます。 Gingerbread2.3.x と newer は 64 ビット環境が必要です。古いバージョンでは 32 ビットが使用できます。 ハードウェア/ソフトウェアの要件とUbuntu/Macの設定については、「要求」を参照します。 AOSPマスターには、事前ビルド/jdk/ で OpenJDK を準備しました。 古いブランチは、別の OpenJDK インストールが必要で、「JDK 要件」にマッチします。

Ubuntu≥15.04 では、履歴コマンドは OpenJDK8 をインストールします。 ソースは、OpenJDK8パッケージが利用できなくなったと述べていますが、15.04パッケージは、この手順を使用して15.10/16.04パッケージとは異なり、機能しました。 古いreleases.ubuntu.com からこれらの64ビット .deb ファイルをダウンロードし、SHA256 を比較します。ダウンロードはここに行われていません。

```sh
sudo apt-get update
sudo apt-get install openjdk-8-jdk
```

| パッケージ | SHA256 |
| --- | --- |
| リファレンス: Openjdk-8-jre-headless_8u45-b14-1_amd64.deb | Publish Date:2017-05-01TSFM:MS皮鞋 X 千代洋服,紳裝入門提案 |
| リファレンス: Openjdk-8-jre_8u45-b14-1_amd64.deb | アドレス: 090-57-8939 |
| リファレンス: Openjdk-8-jdk_8u45-b14-1_amd64.deb | 寸法: Ø Ø Ø Ø の mm の mm の mm の mm の mm の mm の mm の mm の mm の mm の mm の mm の mm の mm の mm の mm の mm の mm の mm の mm の mm の mm の mm の mm の mm の mm の mm の mm の mm の mm の mm の mm の mm の mm の mm の mm の mm の mm の mm の mm の mm の mm の mm の mm の の mm の mm の の の mm の mm の の の mm の mm の mm の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の の |

ダウンロードしたパッケージごとにdpkgを個別に実行します。 依存関係のエラーはapt-get -f installで修復されます。 デフォルトJava/javacを、更新代替オプションで選択します。 PDF は 2 つのコマンドを連結します。以下は区切られます。 Java バージョンエラーを作成するには、「Javaバージョンが間違っている」という参照をします。

```sh
sha256sum {downloaded.deb file}
sudo apt-get update
sudo dpkg -i {downloaded.deb file}
sudo apt-get -f install
sudo update-alternatives --config java
sudo update-alternatives --config javac
```

Historical64-bit Ubuntu14.04 の依存関係リストは以下の通りです。 CNは、libssl-dev、libblz4-tool、およびPython-dev、ENからabsentを含む。 SELinuxポリシーの分析は、Python-networkx が必要です。LDAP ユーザーが ART ホスト テストを実行している場合には、libnss:i386 が必要です。

```sh
sudo apt-get install git-core gnupg flex bison gperf build-essential zip curl zlib1g-dev gcc-multilib g++-multilib libc6-dev-i386 lib32ncurses5-dev x11proto-core-dev libx11-dev lib32z-dev ccache libgl1-mesa-dev libxml2-utils xsltproc unzip python-pyelftools python3-pyelftools device-tree-compiler libfdt-dev libfdt1 libssl-dev liblz4-tool python-dev
```

歴史あるGNU/Linux USBルールは、名前付き正規のユーザーアクセスを許可します。 根は /etc/udev/rules.d/51-android.rules を作成し、取り替えます <username> 認証されたユーザーと、デバイスを規則に再接続して適用します。 Ubuntu8.04.x/10.04.x で動作するように報告された。他のバージョンでは異なる設定が必要である。 参考:http://source.android.com/source/initializing.html.

```text
# adb protocol on passion (Rockchip products)
SUBSYSTEM=="usb", ATTR{idVendor}=="2207", ATTR{idProduct}=="0010", MODE="0600", OWNER="<username>"
```

## 付録B:SSHのキー {#appendix-b-ssh-keys}

B-1: ユーザ@hostをメールに置き換えるRSAキーを生成します。 id_rsa とパスフレーズをプライベートに保ちます。id_rsa.pub だけを SDK リリースサーバ管理者に送信します。 スクリーンショットは、このタスクで生成されたキーではなく、元の例です。

```sh
ssh-keygen -t rsa -C "user@host"
```

![RSAキー生成例](/docs/rockchip-android14-sdk/images/keygen-en.webp)

RSAキー生成例 - 元のソース図、PDFページ60(EN)。

![生成されたキーファイル名](/docs/rockchip-android14-sdk/images/public-key-en.webp)

生成されたキーファイル名 - 元のソース図、PDFページ60(EN)。

B-2: キーホルダーをインストールし、評価ラインを~/.bashrcに追加します。 再ログインして、鍵生成パスフレーズを1つ存在すれば入力します。 id_rsaは、秘密鍵のファイルの名前をつけます。 結果の所有権とエージェントの違いを理解しない限り、ルーチンキーの使用のためにsudo/rootを避けてください。

```sh
sudo aptitude install keychain
vim ~/.bashrc
# Add to ~/.bashrc:
eval `keychain --eval ~/.ssh/id_rsa`
```

B-3: ソースは、ターゲットのid_rsaを~/.ssh/id_rsaに安全にコピーすることにより、複数の認定マシン上の同じアイデンティティを使用して説明しています。 同じ秘密の資格を広め、第三者や信頼できない機械に送らないでください。 間違った秘密鍵は、示された認証障害を生成します。正しいアイデンティティはクローニングを許可します。 ソースエラー「キーを使用して署名するエージェントの許可された失敗」(ソースのスペル)については、ssh-add ~/.ssh/id_rsaを実行します。

![間違ったアイデンティティ/認証エラー](/docs/rockchip-android14-sdk/images/wrong-key-en.webp)

間違ったアイデンティティ/認証エラー - 元のソース図; PDFページ61(EN)。

![正しいアイデンティティでクローンする](/docs/rockchip-android14-sdk/images/clone-success-en.webp)

正しいアイデンティティでクローン - 元のソース図、PDFページ61(EN)。

```sh
ssh-add ~/.ssh/id_rsa
```

B-4: 男 ssh_config に相談して下さい。 ソースコピーシステム ssh_config に ~/.ssh/config に、IdentityFile として ~/.ssh1/id_rsa を使用して編集し、識別を切り替えます。 この例を適応させる前に、既存のユーザー設定を保存します。 コピーオーバーライトの設定が上書きされます。

```text
man ssh_config
cp /etc/ssh/ssh_config ~/.ssh/config
vi .ssh/config
# Relevant ssh_config directive:
IdentityFile ~/.ssh1/id_rsa
```

![ssh_configマニュアル](/docs/rockchip-android14-sdk/images/ssh-manual-en.webp)

ssh_configマニュアル - 元のソース図; PDFページ62(EN)。

![代替IDファイル](/docs/rockchip-android14-sdk/images/ssh-config-en.webp)

代替IDファイル - 元のソース図、PDFページ62(EN)。

B-5: サーバは、キーのダウンロード数/IPを監視し、異常な使用時にダウンロード権限を無効にすることができます。 秘密鍵を守り、第三者に再承認しないようにします。 B-6: 上記のような公開鍵を生成し、公開鍵ファイルをfae@rock-chips.comに送信してSDKダウンロードアクセスを適用します。 メールでのお問い合わせ、鍵生成、またはアクセスのご依頼は、こちらで行いません。

{% endraw %}
