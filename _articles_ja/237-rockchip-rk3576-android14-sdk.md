---
title: RockchipRK3576アンドロイド14 SDK完全な開発ガイド
description: RockchipRK3576 Android 14 SDK 完全開発ガイド — V1.0.0、RKR4、GKI、ADB、DTS、FAQ
excerpt: RockchipRK3576アンドロイド14 SDK完全な開発ガイド
translation_key: 237-rockchip-rk3576-android14-sdk
slug: 237-rockchip-rk3576-android14-sdk
lang: ja
date: '2026-10-26'
author: ArmSoM 編集部 · Rockchip 資料に基づく
category: android
products: []
tags:
- ArmSoM
- Rockchip
- RK3576
- アンドロイド14
- SDK
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

# RockchipRK3576アンドロイド14 SDK完全な開発ガイド

ArmSoMプラットフォーム参照: この記事では、メーカーのRK3576 Android 14 SDK V1.0.0ガイドの完全な技術的なコンテンツを紹介します。ハードウェア検証済みのArmSoMの書き込み手順ではありません。 SoC、回路図、DTS、SDKリリース、およびストレージのレイアウトを適応前にチェックします。 ハードウェアテストは行いません。 ソーススクリーンショット、パフォーマンスのアドバイス、例はArmSoM測定ではありません。 書き込みまたはパーティションの変更前にバックアップします。 元のコード識別子と履歴例は保存されます。重要なソースの違いやリスクは最後にリストされています。

コードブロックは、PDF のラップ、タイポグラフィ引用符、ダッシュを保持するライン・バイ・ラインのソースの転写です。 長いコマンド/パッチは包まれ、盲目に貼り付けられてはならない。 例えば、appendix は 2 つの更新代替コマンドを `--config javasudo` に結合し、`sudo update-alternatives --config java` と `sudo update-alternatives --config javac` をそれぞれチェックします。 助け出力の Linux_Upgrade_Tool_v2.26 は古い例です; RK3576 の条件は少なくとも 2.30 で指定します。

## RK3576 Android 14 SDKをダウンロードして構築 {#downloading-and-building-the-rk3576-android-14-sdk}

### ソースコードのダウンロード {#downloading-the-source-code}

#### アドレスをダウンロード {#download-address}

```text
repo init --repo-url https://gerrit.rock-chips.com:8443/repo-release/tools/repo
-u https://gerrit.rock-chips.com:8443/Android_U/manifests -b rk3576 -m
Android14.xml
```

リクエスト権限を明示した場合は、ダウンロードアドレスは次の通りです。

```text
repo init --repo-url https://gerrit.rock-chips.com:8443/repo-release/tools/repo
-u https://gerrit.rock-chips.com:8443/Android_U/manifests -b rk3576 -m
Android14_Express.xml
```

#### サーバミラーリングをダウンロード {#download-server-mirroring}

```text
repo init --repo-url https://gerrit.rock-chips.com:8443/repo-release/tools/repo
-u https://gerrit.rock-chips.com:8443/Android_U/manifests -b rk3576 -m
Android14.xml --mirror
```

リクエスト権限を明示した場合は、ダウンロードアドレスは次の通りです。

```text
repo init --repo-url https://gerrit.rock-chips.com:8443/repo-release/tools/repo
-u https://gerrit.rock-chips.com:8443/Android_U/manifests -b rk3576 -m
Android14_Express.xml --mirror
```

Note: repoは、Pythonスクリプトを使用してGoogleが開発したスクリプトの呼び出しgitで、主にAndroidプロジェクトソフトウェアlibをダウンロードし、管理するために使われています。 ダウンロードアドレスは以下の通りです。

```text
git clone https://gerrit.rock-chips.com:8443/repo-release/tools/repo
```

一般的に、RockchipFAEのコンタクトは、SDKソースコードを迅速に取得できるように、対応するバージョンSDKの初期圧縮パッケージを提供します。 たとえば、Rockchip_Android14.0_SDK_RELEASE.tar.gz.* を呼び出して、初期パッケージを取得した後に、ソースコードを次のコマンドで同期できます。

```text
mkdir RK3576_Android14.0_SDK_RELEASE
cat RK3576_Android14.0_SDK_RELEASE.tar.gz* | tar -zx -C
RK3576_Android14.0_SDK_RELEASE
cd RK3576_Android14.0_SDK_RELEASE
.repo/repo/repo sync -l
.repo/repo/repo sync -c
```

### 独自のリポジトリコードサーバの設定 {#set-up-your-own-repo-code-server}

#### 社会招聘 {#environment}

リモートログイン、プロジェクト管理用のgit、パブリックキーとプライベートキー管理ツール用のKeychainをインストールできます。

```text
sudo apt-get install openssh-server git keychain
```

#### ギトライトを設定する {#set-up-gitolite}

##### サーバー側操作 {#server-side-operation}

サーバーアドレス: 10.10.10.206 説明の一例として。

1. git アカウントを作成します。

```text
sudo adduser --system --shell /bin/bash --group git
sudo passwd git
```

2. 'git' のアカウントとしてサーバーにログインします。

3. '~/.ssh/authorized_keys' が空か存在しないことを確認してください。

4. サーバ管理者の公開鍵を '~/ yourname.pub' にコピーします。

5. 糸石のソースコードをダウンロードします。

```text
git clone https://github.com/sitaramc/gitolite.git
```

6. git ユーザディレクトリに bin ディレクトリを作成します。

```text
mkdir -p ~/bin
```

7. 下記のコマンドで、gitoliteをインストールし、インストール方法は異なるバージョンで異なります。 ソースコードのドキュメントを参照してください。

```text
gitolite/install -to ~/bin
```

8. 管理者を設定します。

```text
~/bin/gitolite setup -pk YourName.pub
```

##### クライアント側操作 {#client-side-operation}

1. サーバのジャイトライト管理倉庫をクローンする。

```text
git clone ssh://git@10.10.10.206/gitolite-admin.git
```

2. ユーザの公開鍵を gitolite ディレクトリに追加します。

```text
cp username.pub keydir/username.pub
```

3. 管理者ユーザを追加します。

```text
vi conf/gitolite.conf
@admin = admin1 admin2 admin3
repo gitolite-admin
RW+     =   @admin
```

#### セットアップレポミラー {#set-up-repo-mirror}

##### サーバー側操作 {#server-side-operation-1}

1. 'git' のアカウントとしてサーバーにログインします。

2. ルートディレクトリにあるリポジトリツールをダウンロードします。

```text
git clone https://gerrit.rock-chips.com:8443/repo-release/tools/repo
```

3. 新しい RK_Android14_mirror ディレクトリを作成します。

```text
mkdir RK_Android14_mirror
```

4. RK_Android14_mirrorディレクトリを入力してください。

```text
cd RK_Android14_mirror
```

5. RK Android14 SDK ミラーをダウンロードします。

```text
repo init --repo-url https://gerrit.rock-chips.com:8443/repo-release/tools/repo
-u https://gerrit.rock-chips.com:8443/Android_U/manifests -b rk3576 -m
Android14.xml --mirror
```

6. 倉庫グループ許可を作成します。

```text
.repo/repo/repo list -n > android_u.conf
sed -i 's/^/@android_t = RK_Android14_mirror\/&/g' android_u.conf
```

##### クライアント側操作 {#client-side-operation-1}

1. クライアント側で ·gitolite-admin/conf/· サーバ側で android_u.conf をコピーします。

2. グループ権限を追加します。

```text
vi conf/android_u.conf
@usergroup = user1 user2 user3
repo @android_u
R   = @usergroup
RW+ = @admin
```

```text
vi conf/gitolite.conf
include "android_u.conf"
```

3. 自社の新しいマニフェスト倉庫を作成します。

```text
vi conf/android_u.conf
@android_u = Android_T/manifests_xxx
```

#### クライアント側操作 {#client-side-operation-2}

1. クライアント側でmanifests_xxx倉庫をダウンロードし、manifests_xxxをダウンロードしてください。他のクライアント側の倉庫git

```text
git clone ssh://git@10.10.10.206/Android_u/manifests_xxx.git
```

2. クライアント側のオリジナルマニフェスト倉庫をダウンロードしてください。

```text
git clone ssh://git@10.10.10.206/Android_U/manifests.git
```

3. manifest.xmlファイルをmanifest_xxx倉庫に新しく作成しました。元のマニフェストの下のファイルをmanifests_xxxにコピーします

```text
cd manifests_xxx
cp -rf manifests/*.xml manifests_xxx/
```

コピーファイルをチェックする

```text
git status

 Android14.xml
 Android14_Express.xml
 default.xml
 include/rk3576_repository.xml
 include/rk_checkout_from_aosp.xml
 include/rk_modules_repository.xml
 remote.xml
 remove_u.xml
 remove_unused.xml
```

ローカルコミット

```text
git add -A
git commit -m "init xxx"
```

リモートブランチへプッシュ

```text
git push origin master:master
```

4. 独自のコードのダウンロードリンクを作成します。 ルートディレクトリにあるリポジトリツールをダウンロード

```text
git clone https://gerrit.rock-chips.com:8443/repo-release/tools/repo
```

上記の手順に従って、独自のコードダウンロードリンクは以下のとおりです。

```text
mkdir Android14
cd Android14
~/repo/repo init -u ssh://git@10.10.10.206/Android_U/manifests_xxx.git -m
Android14.xml
```

サーバアドレスである: //10.10.10.206 上記の手順で独自のリポジトリサーバーのセットアップを完了することができます。また、同僚とコードサーバーのリンクを共有して連携することができます。

### コード管理 {#code-management}

上記の手順でコードサーバを設定した後、ほとんどのコード倉庫ではRKのデフォルトブランチを使用します。 倉庫が自分のコードを変更する必要がある場合は、次の手順を操作できます。

#### 独自のコードブランチを切り替える {#switch-your-own-code-branches}

1. 変更が必要なコード倉庫を入力し、カーネルディレクトリを例にまとめて説明します。

```text
cd kernel-6.1
```

2. ローカルブランチを切り替える。

```text
git checkout remotes/m/master -b xxx_branch
```

3. xxx_branchをリモートサーバにプッシュする。

```text
git push rk29 xxx_branch:xxx_branch
```

そこまで、rk29はリモートで、タブキーによって自動的に完了することができます

4. .repo/manifestsディレクトリを入力して、マニフェストによって任命されるブランチを変更します。.repo/manifestsディレクトリを入力し、 grep kernelでカーネル倉庫に対応するマニフェストの場所を見つけることができます

```text
cd .repo/manifests
```

```text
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
-  <project path="kernel" name="rk/kernel" remote="rk29"
revision="refs/tags/android-14.0-mid-rkr1"/>
+  <project path="kernel" name="rk/kernel" remote="rk29" revision="xxx_branch"/>

   <project path="bootable/recovery/rkupdate"
name="platform/bootable/recovery/rk_update" remote="rk"
revision="refs/tags/android-14.0-mid-rkr1"/>
   <project path="bootable/recovery/rkutility"
name="platform/bootable/recovery/rk_utility" remote="rk"
revision="refs/tags/android-14.0-mid-rkr1"/>
```

5. 変更されたマニフェストをリモートブランチに送信します。

```text
git add include/rk_modules_repository.xml
git commit -m "change kernel branch on xxx_branch"
git push origin default:master
```

倉庫をマニフェストした後、他の同僚は自分のブランチのカーネルコードを同期させることができます。

#### コード修正提出 {#code-modification-submittal}

上記の手順に従ってブランチを切り替えた後、ブランチに修正をコミットし、xxx_branchに直接プッシュすることができます。

#### RKコードの同期 {#synchronize-rk-codes}

1. サーバー側のRKコードを同期させる必要があります。

```text
cd RK_Android14_mirror
```

```text
.repo/repo/repo sync -c
```

2. RK が変更するマニフェストはクライアント側と組み合わせています。 RK の元のマニフェスト倉庫をダウンロードしてください。

```text
git clone //10.10.10.206/wlq/test/manifests.git
```

マニフェスト(RKオリジナル)とmanifests_xxx(yourselves)は、RKが自社倉庫に修正する異なる部品を組み合わせるコントラストツールと比較しています(主にタグを変更し、倉庫を外すなど) 比較して確認した後、変更はmanifests_xxxにプッシュされます。 倉庫がこのステップで変更されているか確認でき、次のステップでは、変更された倉庫を組み合わせます。

3. ディレクトリは、RKが手動でブランチに変更するマージをプッシュする必要があります。 カーネルを例に挙げる: 現時点でポイントされたリモートブランチをチェックする

```text
wlq@wlq:~/home1/test2/kernel-6.1$ git branch -av
* android-11.0-mid-rkr7   0bde59fad73a ARM: configs: rockchip_defconfig enable
ION_CMA_HEAP
  xxx_branch              0bde59fad73a ARM: configs: rockchip_defconfig enable
ION_CMA_HEAP
  remotes/m/master        -> rk29/xxx_branch
  remotes/rk29/xxx_branch 0bde59fad73a ARM: configs: rockchip_defconfig enable
ION_CMA_HEAP
```

現時点で指しているブランチは、リモート/m/マスター→rk29/xxx_branch ローカルブランチ(リモートブランチからのスウィッチ)を作成することです。

```text
git checkout remotes/m/xxx_branch -b local_xxx_branch
```

現在、RK が公開している最新のタグをチェック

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

現在、Android14の最新のタグは android-14.0-mid-rkr1 がローカルブランチにアンドロイド-14.0-mid-rkr1 を組み合わせて見つけることができます。

```text
git merge android-14.0-mid-rkr1
```

競合があるかどうかを確認してください。 紛争がある場合、まず紛争を解決します。 競合がない場合、次のステップを実行できます。リモートブランチに結合されたコードを押します

```text
git push rk29 local_xxx_branch:xxx_branch
```

ほかのディレクトリは、この方法でまとめて提出することができます

#### カーネルコードパスの説明 {#kernel-code-path-description}

Android14 は、カーネルの version 6.1 をサポートし、プロジェクトカーネル-6.1 ディレクトリにあるカーネルソースコードをカーネルでサポートします。

#### コードコンパイル {#code-compiling}

##### ランチアイテムの説明 {#lunch-item-description}

| ランチメニュー | 適応されるチップ | その他の記述 |
| --- | --- | --- |
| rk3576_uユーザー | RK3576 | アンドロイド14製品、RK3576開発ボードハードウェアと互換性があり、生産で使用したユーザーバージョンとしてコンパイルされ、Androidシステム64ビットおよび32ビットをサポートしています |
| rk3576_u ユーザデバッグ | RK3576 | アンドロイド14製品、RK3576開発ボードに適応したハードウェア、開発およびデバッグに使用するユーザーデバッグバージョンとしてコンパイルされた、Androidシステムは64ビットと32ビットをサポートしています |

##### コマンドをコンパイルするキー {#one-key-compiling-command}

```text
./build.sh -UKAup
（ WHERE: -U = build uboot
       -C = build kernel with Clang
       -K = build kernel
       -A = build android
       -p = will build packaging in IMAGE
       -o = build OTA package
       -u = build update.img
       -v = build android with 'user' or 'userdebug'
       -d = huild kernel dts name
       -V = build version
       -J = build jobs
   ------------you can use according to the requirement, no need to record
uboot/kernel compiling commands------------------
 ）

============================================================
Please remember to set the environment variable before using the one key
compiling command, and select the platform to be compiled, for example:
source build/envsetup.sh
lunch rk3588_t-userdebug
============================================================
```

#### コマンドのまとめをコンパイルする {#compiling-command-summary}

| ソーク | 型 号 | 参照モデル | アンドロイド | 1つのキーコンパイル | カーネルコンパイル | ubootコンパイル |
| --- | --- | --- | --- | --- | --- | --- |
| RK3576 | EVB | rk3576-evb1-v10の特長 | build/envsetup.sh;lunch rk3576_u-userdebug | ./build.sh -AUCKu (アレクチュ) | ./build.sh -K | ./build.sh -U |

#### GKI {#gki}

RK3576プラットフォームでGKI(カーネルイメージ)機能を有効にするには、次の手順を実行します。

```text
wlq@sys2206:~/b0_A14_bringup/device/rockchip/rk3576$ git diff
diff --git a/rk3576_u/BoardConfig.mk b/rk3576_u/BoardConfig.mk
index eb52fb6..f59df62 100755
--- a/rk3576_u/BoardConfig.mk
+++ b/rk3576_u/BoardConfig.mk
```

```text
@@ -14,7 +14,7 @@
 # limitations under the License.
 #
 BUILD_WITH_GO_OPT := false
-BOARD_BUILD_GKI := false
+BOARD_BUILD_GKI := true

 BOARD_GRAVITY_SENSOR_SUPPORT := true
```

BOARD_BUILD_GKI := false 以降、AB 関数は自動的に閉じます。 詳細は、RKDocs/android/《Rockchip_Developer_Guide_Android14_GKI_CN》のドキュメントをご覧ください。

#### その他のコンパイル指示 {#other-compiling-instruction}

##### アンドロイド14.0は直接kernel.imgおよびresource.imgを点滅できません {#android140-cannot-directly-flash-kernelimg-and-resourceimg}

以下のコンパイルは、非GKIのみに適用されます。 GKIは、RKDocs/android/《Rockchip_Developer_Guide_Android14_GKI_CN》のドキュメントを参照ください。 kernel.imgとresource.imgのAndroid 14.0はboot.imgに含まれています。 カーネルをコンパイルするには、build.sh -AKコマンドを使用します。 コンパイル後、ロックデフでboot.imgを焼く。 このプロセスは、Androidの応答を伴うので、コンパイル時間は比較的長いです。 カーネルを別々にコンパイルするために、次のメソッドを使用することをお勧めします。 コンパイルのboot.img原則を分離してカーネルをコンパイル:コンパイルされたkernel.imgとresource.imgをカーネルディレクトリに旧boot.imgと置換します。 たとえば、RK3576 プロトタイプを撮るには、コンパイル時に対応する boot.img と DTS を置き換えます。 ここでは、BOOT_IMG=./rockdev/Image-rk3576_u/boot.imgは、古いboot.imgのパスを指定します。 コマンドは以下のようにします。環境にクランをエクスポートする

```text
cd kernel-6.1
export PATH=../prebuilts/clang/host/linux-x86/clang-r487747c/bin:$PATH
alias msk='make CROSS_COMPILE=aarch64-linux-gnu- LLVM=1 LLVM_IAS=1'
```

```text
rk3576:
msk ARCH=arm64 rockchip_defconfig android-14.config rk3576.config && msk
ARCH=arm64 BOOT_IMG=../rockdev/Image-rk3576_u/boot.img rk3576-evb1-v10.img -j32
```

コンパイル後に機械の起動位置に直接カーネル6.1のカタログの下にboot.imgをフラッシュして、フラッシュ時にパーティションテーブル(parameter.txt)をロードしてください。

#### 画像の書き込み {#image-flashing}

##### 画像書き込みツール {#image-flashing-tool}

Android14は、USBドライバのDriverAssitantをV5.1.1バージョンにアップデートする必要があります。 アップグレードを行うツールの指示章を参照することができます。 Windows の書き込み用具: Windows の RK3576 のプラットホームのためのファームウェアの焼却用具は版の使用を要求します

3.28 以上

```text
RKTools/windows/AndroidTool/AndroidTool_Release_v3.28
```

![元の技術的な図 1](/docs/rockchip-rk3576-android14-sdk/assets/en-p014-figure-01.webp)

Linux の書き込みツール: RK3576 プラットフォームで書き込みするファームウェアは、Linux アップグレードツール バージョン 2.30 以降が必要です。 ツールの場所: `RKTools/linux/Linux_Upgrade_Tool/Linux_Upgrade_Tool_v2.30`。

ツールの指示章には、詳細があります。

##### 映像の指示 {#image-instruction}

コンパイルが完了すると、次のファイルを生成します。

```text
rockdev/Image-rk3576_u/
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

次のファイルをフラッシュするだけで:

```text
rockdev/Image-rk3576_u/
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

または、直接update.imgを点滅することができます

##### 映像の指示 {#image-instruction-1}

| コンテンツ | インフォメーション |
| --- | --- |
| boot.img | ラムディス、カネル、dtb を含む |
| boot-debug.img | boot.imgとboot-debug.imgの違いは、ユーザイメージがルート操作を行うためにこのboot.imgをフラッシュできるということです |
| dtbo.img | デバイスツリーオーバーレイは、後述のdtbo章命令を参照 |
| config.cfg | フラッシュツールの構成ファイル、フラッシュツールでフラッシュする必要なオプションを直接ロードできます。 |
| MiniLoaderAll.bin | 第一レベル積込み機を含む |
| misc.img | 回復ワイプブートのシンボル情報を含む, 書き込みした後、回復を入力する |
| parameter.txt | パーティション情報を含む |
| pcba_small_misc.img | pcbaのブートのシンボル情報を含んで、書き込みの後でそれは簡単なpcbaモードに入ります |
| pcba_whole_misc.img | pcbaのブートのシンボル情報を含んで、書き込みの後で完全なpcbaモードに入ります |
| recovery.img | 回復ラムディス、カネル、dtb を含む |
| super.img | odm、vendor、システムパーティションのコンテンツを含む |
| trust.img | RK3566/RK3568のために作り出されないBL31、BL32を含んで、フラッシュ無し |
| uboot.img | ubootイメージを含む |
| vbmeta.img | AVB検証に利用するAVB認証情報を含む |
| update.img | 上記の img ファイルを含むフラッシュ、ツールに使用できるため、画像パッケージ全体を直接点滅させることができます。 |

#### 汎用カーネルイメージ(GKI) {#generic-kernel-imagegki}

GMS および EDLA を認証する Android 14 製品はすべて、カーネルに GKI を使用する強制的です。GKI の設定とコンパイルのドキュメントを参照してください。RKDocs/android/Rockchip_Developer_Guide_Android14_GKI_CN.pdf

#### ダイナミックなパーティションをフラッシュするためにfastbootを使用する {#use-fastboot-to-flash-dynamic-partition}

R の新しい装置は動的仕切りを支え、既にシステム/ベンダー/odm/product/system_ext の仕切りを取除きます。 super.imgをフラッシュしてください。 ストロボトッドはシステム/ベンダー/odmだけをフラッシュできます。 最新版のadbとfastbootは、最新のものでなければなりません。 SDK は、コンパイルされたツールパッケージを提供します。

```text
RKTools/linux/Linux_adb_fastboot (Linux_x86 version)
RKTools/windows/adb_fastboot (Windows_x86 version)
```

コマンドを使用して動的パーティションをフラッシュします。

```text
adb reboot fastboot
fastboot flash vendor vendor.img
fastboot flash system system.img
fastboot flash odm odm.img
```

Note: 起動モードに入った後、以下の画面にデバイスの相対情報が表示されます。

![元の技術的な図2](/docs/rockchip-rk3576-android14-sdk/assets/en-p016-figure-01.webp)

注意: 動的でないパーティションでfastbootを使用するときにブートローダを入力してください。

```text
adb reboot bootloader
```

GSI をフラッシュする方法:

デバイスがロック解除された後、fastbootd を入力すると、GSI の system.img と misc.img の画像のフラッシュだけが必要になり、書き込みした後は工場出荷時のリセットを行うための回復に入ります。 下記のように完全な書き込みプロセスに添付します。

1. ブートローダーに再起動し、ロック->デバイスをアンロックします。

```text
adb reboot bootloader
fastboot oem at-unlock-vboot ## for the customers already flashing avb public
key, please refer to the corresponding document to unlock.
```

2. 工場出荷時の設定にリセット、fastbootd に再起動します。

```text
fastboot flash misc misc.img
fastboot reboot fastboot  ## now it will enter fastbootd
```

3. フラッシュGSIを開始

```text
fastboot delete-logical-partition product  ## (optional) for the device with
small partition space, you can execute this command to delete product partition
first and then flash GSI
fastboot flash system system.img
fastboot reboot  ## after flashing successfully, reboot the device
```

DSU(ダイナミックシステムアップデート)を使用して、GSIをフラッシュしたり、現在のRockchipプラットフォームはデフォルトでDSUをサポートしています。 大容量メモリを必要とするため、1G DDR以上のデバイスでの使用は推奨しておりません。 DSUの取扱説明書と使用方法は、Androidの公式サイトを参照してください。https://source.android.com/devices/tech/ota/dynamic-system-updates Note 1: VTSをテストするときは、コンパイルされたboot-debug.imgをブートパーティションにフラッシュする必要があります。 注2:CTS-ON-GSIのテストでは、boot-debug.imgをフラッシュする必要はありません。 ※3:GSIイメージは、テスト用にGoogleが公開した署名で終了いたしました。

### DTBO機能 {#dtbo-function}

アンドロイド10.0以上のバージョンでは、開発中にdtbo.imgをフラッシュし、複数の製品と互換性のあるデバイスツリーオーバーレイ機能をサポートしています。 変更方法:

1. テンプレートファイル(または指定)を検索します。

```text
get_build_var PRODUCT_DTBO_TEMPLATE
```

たとえば:

```text
PRODUCT_DTBO_TEMPLATE := $(LOCAL_PATH)/dt-
overlay.in(device/rockchip/rk576/rk3576_u/dt-overlay.in)
```

2. 必要なノードを追加または変更します。例えば:

```text
/dts-v1/;
/plugin/;
```

```text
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

Note: dtbo を使うと、 alias がなければ、 うまく上書きできない

### fstab ファイルの修正 {#modify-fstab-file}

1. テンプレートファイル(または指定)の罰金:

```text
get_build_var PRODUCT_FSTAB_TEMPLATE
```

たとえば:

```text
PRODUCT_FSTAB_TEMPLATE := device/rockchip/common/scripts/fstab_tools/fstab.in
```

2. 変更: パーティションのマウントを追加し、swap_zramパラメータを変更し、データパーティションのフォーマットを変更するなど

### parameter.txtの修正 {#modify-parametertxt}

Android 14 は、parameter.txt を生成し、設定パラメータに従って parameter.txt をコンパイルするためのツールを追加します。 設定テンプレートファイルが無い場合は、変更したparameter.txtファイルを見つけて追加します。

1. テンプレートファイル(または指定)を検索します。

```text
get_build_var PRODUCT_PARAMETER_TEMPLATE
```

たとえば:

```text
PRODUCT_PARAMETER_TEMPLATE :=
device/rockchip/common/scripts/parameter_tools/parameter.in
```

2. パーティションサイズ設定(以下に例):

```text
BOARD_SUPER_PARTITION_SIZE := 2688548864
BOARD_DTBOIMG_PARTITION_SIZE := xxxx
BOARD_BOOTIMAGE_PARTITION_SIZE := xxxxx
BOARD_CACHEIMAGE_PARTITION_SIZE := xxxx
```

3. パラメータ生成ツールを使用しないこと:parameter.txtファイルをデバイスディレクトリに追加するだけです。例えば:

```text
device/rockchip/rk3576/rk3576_u/parameter.txt
```

4. ツールを使用して parameter.txt(以下に例を示します):

```text
parameter_tools --input
device/rockchip/common/scripts/parameter_tools/parameter.in --firmware-version
14.0 --machine-model rk3576 --manufacturer rockchip --machine rk3576_u --
partition-list
uboot_a:4096K,trust_a:4M,misc:4M,dtbo_a:4M,vbmeta_a:4M,boot_a:33554432,backup:30
0M,security:4M,cache:300M,metadata:4096,frp:512K,super:2G --output
parameter_new.txt
```

注: OTA による大きなバージョンのアップグレードが必要な場合は、以前のバージョンの parameter.txt を直接使用してください。

5. たとえば、新しいパーティションを取って下さいベースパラメータを追加します。製品のBoardConfig.mkの定義を与えます:BOARD_WITH_SPECIAL_PARTITIONS のような:BOARD_WITH_SPECIAL_PARTITIONS :=ベースパラメータ:1M、ロゴ:16M

```text
device/rockchip/rk3576/rk3576_u/BoardConfig.mk
+++ b/BoardConfig.mk
@@ -494,4 +494,11 @@ ifeq ($(strip $(BOARD_TWRP_ENABLE)), true)
+BOARD_WITH_SPECIAL_PARTITIONS := baseparameter:1M
```

BOARD_WITH_SPECIAL_PARTITIONSをRebuildParameter.mkに追加

```text
device/rockchip/common/build/rockchip/RebuildParameter.mk
+ifneq ($(strip $(BOARD_WITH_SPECIAL_PARTITIONS)), )
+partition_list := $(partition_list),$(BOARD_WITH_SPECIAL_PARTITIONS)
+endif
```

### アンドロイドの共通の構成 {#android-common-configuration}

#### 製品のランチを作る {#create-product-lunch}

ここでは、RK3576プラットフォームに基づいて「rk3576_new_u」という名前の新しい製品を作成する手順は次のとおりです。

1. デバイス/ロックチップ/ rk3576 ディレクトリに移動します。

2. デバイス/ロックチップ/ rk3576 ディレクトリーの rk3576_new_u という名前の新しいディレクトリを作成します。

3. デバイス/ロックチップ/ rk3576 の下の既存の rk3576_u 製品ディレクトリを参照してください。 rk3576_u ディレクトリをコピーして rk3576_new_u に名前を変更することで起動できます。 ディレクトリをコピーするために、次のコマンドを使うことができます。

```text
cp -r rk3576_u rk3576_new_u
```

4. ディレクトリをコピーしたら、rk3576_new_u ディレクトリに移動します。

5. 文字列のすべての発生を置換する rk3576_u とりあえず rk3576_new_u ファイルの内側に rk3576_new_u ディレクトリ。 sed や手動でファイルを編集して変更を加えるなどのツールを使うことができます。 例えば、sed コマンドを以下のように使うことができます。

```text
sed -i 's/rk3576_u/rk3576_new_u/g' *
```

このコマンドは、rk3576_new_u ディレクトリ内のすべてのファイルで rk3576_new_u と rk3576_u のすべての発生を置き換えます。

6. 変更をしたあと、新製品のrk3576_new_uは、さらなるカスタマイズと開発の準備が整っています。

### カーネルのdts命令 {#kernel-dts-instruction}

#### 新製品のdtsを作成する {#create-new-product-dts}

対応するdtsを、次の表の構成に従って選択して、新しい製品dtsを作成することができます。

| ソーク | PMIC | タイプ | モデル | DTS |
| --- | --- | --- | --- | --- |
| RK3576 | RK806 | EVB | RK3576 EVB1 | rk3576-evb1-v10の特長 |
| RK3576 | RK806 | EVB | RK3576 EVB1 + RK628 | rk3576-evb1-v10-rk628-hdmi2csi |

### パッチリリース {#patch-release}

Redmineシステムは、随時重要なパッチを解放します。リンクは以下の通りです。

```text
https://redmine.rock-chips.com/projects/rockchip_patch/issues
```

パッチリリースのリアルタイムメール通知を次の方法で受け取ることができます。ステップ1:ログインして、Redmineシステムにログインして、Rockchipに登録されたRedmineアカウントでRedmineアカウントに移行します。

ステップ2:アカウントにアクセスする

![元の技術的な図3](/docs/rockchip-rk3576-android14-sdk/assets/en-p021-figure-01.webp)

ステップ3:メール通知タイプを選択 下記図で、選択した項目のすべての通知を受信するためにメール通知ドロップダウンを選択します

![元の技術的な図4](/docs/rockchip-rk3576-android14-sdk/assets/en-p021-figure-02.webp)

ステップ4: 下記のパッチリリース項目を、保存 チェック を選択します。

![元の技術的な図5](/docs/rockchip-rk3576-android14-sdk/assets/en-p021-figure-03.webp)

完了: サブスクリプションが成功すると、Rockchipは、パッチがRedmineに登録されたメールアドレスを介してリリースされると、電子メール通知を受け取ることができます。

### ドキュメントの指示 {#document-instruction}

#### 周辺サポート一覧 {#peripheral-support-list}

DDR/EMMC/NAND FLASH/WIFI/3G/CAMERAのサポートリストは、以下のリンクからRedmineで更新し続ける:

```text
https://redmine.rockchip.com.cn/projects/fae/documents
```

#### カメラIQツール文書 {#camera-iq-tool-document}

```text
external/camera_engine_rkaiq/rkisp2x_tuner/doc/
├── Rockchip_Color_Optimization_Guide_ISP2x_CN_v2.0.0.pdf
├── Rockchip_IQ_Tools_Guide_ISP2x_CN_v2.0.0.pdf
└── Rockchip_Tuning_Guide_ISP21_CN_v2.0.0.pdf
```

#### rknn-toolkit2 SDKとドキュメントの開発 {#rknn-toolkit2-developing-sdk-and-document}

```text
hardware/rockchip/rknn-toolkit2/doc/
```

#### RKDocs の指示 {#rkdocs-instruction}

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
│ ├──
Rockchip_Introduction_Android_Power_On_Off_Animation_and_Tone_Customization_CN&EN.pdf
│ ├── Rockchip_Introduction_Android_Samba_CN.pdf
│ ├── Rockchip_Introduction_Android_Widevine_Project_Start_Preparation_CN.pdf
│ ├── Rockchip_Introduction_Box_Media_Application_CN&EN.pdf
│ ├── Rockchip-Parameter-File-Format-Version1.4-CN.pdf
```

```text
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
│ ├──
Rockchip_Developer_Guide_Audio_Call_3A_Algorithm_Integration_and_Parameter_Debugging_CN.pdf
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
```

```text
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
```

```text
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
```

```text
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
```

```text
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
```

```text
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
```

```text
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

### ツールの使用 {#tool-usage}

#### ストレステスト {#stresstest}

ストレステストツールを使用して、ターゲットデバイス上のさまざまな機能のストレステストを行い、システム全体が安定的に動作していることを確認します。 SDK は、StreessTest アプリケーションを起動し、計算機の「83991906=」コードを入力することで、さまざまな機能の応力テストを実行できます。 主にStrestestツールのテスト項目は次のとおりです。

##### モジュール関連 {#module-related}

カメラの圧力テスト:カメラのオン/オフ、カメラの撮影写真およびカメラ スイッチを含む。 Bluetoothの圧力テスト:Bluetoothのオン/オフを含んで。 Wi-Fi ストレステスト: Wi-Fi オン/オフを含む (ping テストと iperf テストを追加する計画)。

##### 非モジュール関連 {#non-module-related}

フライモードオン/オフテスト

中断し、再開の圧力テスト ビデオ再生の圧力テスト 再起動の圧力テスト 回復圧力テスト ARMの頻度スケーリング テスト GPU の頻度スケーリング テスト DDR の頻度スケーリング テスト

#### PCBAテストツール {#pcba-test-tool}

PCBAのテスト ツールは生産の効率を改善するために生産の間によい、悪いプロダクト特徴をすぐに識別するのに役立つのに使用されています。 現在のテスト項目はパネル(LCD)、無線(Wi-Fi)、Bluetooth、DDR/EMMCの記憶、SDカード、USBのHOST、キー、スピーカーのイヤホーン(Codec)を含んでいます。 試験項目には、自動試験項目や手動試験項目が含まれます。 無線ネットワーク、DDR/EMMC、イーサネットは自動テスト項目です、キー、SDカード、USBのホスト、Codecは手動テスト項目です。 PCBA機能の構成と使用方法の詳細については、以下を参照してください。

```text
RKDocs\android\Rockchip_Developer_Guide_PCBA_Test_Tool_CN&EN.pdf_V1.1_20171222.p
df。
```

#### デバイステスト {#devicetest}

装置テストは工場の装置テスト全体に、主に組み立ての後で周辺コンポーネントが普通働かせるかどうかテスト使用されます。 SDK は、以下に示すように、計算機の「000.=」コードを入力することで、DeviceTest に入ります。

![元の技術的な図6](/docs/rockchip-rk3576-android14-sdk/assets/en-p030-figure-01.webp)

工場では、このインターフェイスに従って対応する周辺機器をテストできます。 チェックを「チェック」をクリックして、アイテムを一つずつテストします。 成功すると、失敗した場合は、失敗したら、画面に最終結果が表示されます。 赤いとは、失敗したアイテム、他はパスであり、工場は試験結果に基づいてそれに応じて修理することができます。 また、お客様がツールをカスタマイズする必要がある場合は、対応するソースコードのFAEにご連絡ください。

#### USBドライバ {#usb-driver}

RockchipUSBドライバのインストールパッケージには、ADBと画像の書き込みドライバが含まれています

```text
RKTools\windows\DriverAssitant_v5.1.1.zip
```

#### 開発書き込みツール {#development-flashing-tool}

##### Windows版 {#windows-version}

RKTools/windows/AndroidTool/AndroidTool_Release_v3.28.zip ツールバージョンは、時間ごとに更新時間、同期および更新時間で行います。

![元の技術的な図 7](/docs/rockchip-rk3576-android14-sdk/assets/en-p031-figure-01.webp)

##### Linux版 {#linux-version}

ツール/Linux/Linux_Upgrade_Tool/Linux_Upgrade_Tool_v2.30.zip

```text
Linux_Upgrade_Tool_v2.26$ sudo ./upgrade_tool -h
Program Data in /home/wlq/.config/upgrade_tool

---------------------Tool Usage ---------------------
Help:             H
Quit:             Q
Version:          V
Clear Screen:     CS
------------------Upgrade Command ------------------
ChooseDevice:           CD
ListDevice:                 LD
SwitchDevice:           SD
UpgradeFirmware:        UF <Firmware> [-noreset]
UpgradeLoader:          UL <Loader> [-noreset]
DownloadImage:          DI <-p|-b|-k|-s|-r|-m|-u|-t|-re image>
DownloadBoot:           DB <Loader>
EraseFlash:             EF <Loader|firmware> [DirectLBA]
PartitionList:          PL
WriteSN:                SN <serial number>
ReadSN:             RSN
----------------Professional Command -----------------
TestDevice:             TD
```

```text
ResetDevice:            RD [subcode]
ResetPipe:              RP [pipe]
ReadCapability:         RCB
ReadFlashID:            RID
ReadFlashInfo:          RFI
ReadChipInfo:           RCI
ReadSector:             RS  <BeginSec> <SectorLen> [-decode] [File]
WriteSector:            WS  <BeginSec> <File>
ReadLBA:                RL  <BeginSec> <SectorLen> [File]
WriteLBA:               WL  <BeginSec> <File>
EraseLBA:               EL  <BeginSec> <EraseCount>
EraseBlock:             EB <CS> <BeginBlock> <BlokcLen> [--Force]
-------------------------------------------------------
```

#### SDのアップグレードとブートを実行するためのツール {#tool-to-implement-sd-upgrading-and-boot}

SDカードのアップグレード、SDカード ブート、SDカードPCBAテストを実装するために使用されます。

```text
RKTools\windows\SDDiskTool_v1.74.zip
```

#### SNツールを書く {#write-sn-tool}

RKTools\windows\RKDevInfoWriteTool-1.3.0.7z 解凍後にインストールします RKDevInfoWriteTool-1.3.0.7z 管理者IDを使用して、ソフトウェアを開く

ツールの指示については、以下を参照してください。

```text
RKDocs\common\RKTools manuals\Rockchip_User_Guide_RKDevInfoWriteTool_CN.pdf
```

#### DDR溶接試験ツール {#ddr-welding-test-tool}

仮想溶接などのハードウェアのコンセクション、トラブルシューティングのハードウェアの問題をテストするために使用されます。

```text
RKTools\windows\Rockchip_Platform_DDR_Test_Tool_V1.38_Release_Annoucement_CN.7z
RKTools\windows\Rockchip_Platform_DDR_Test_Tool_V1.38_Release_Annoucement_EN.7z
```

#### ヒューズの書き込み用具 {#efuse-flashing-tool}

RK3288W/RK3368/RK3399のプラットホームのために適した、ヒューズを点滅するのに使用されています。

```text
RKTools\windows\efuse_v1.37.rar
```

#### efuse/otp の印用具 {#efuseotp-sign-tool}

画像を efuse/otp に署名するために使用されます。

```text
RKTools\windows\SecureBootTool_v1.94.zip
```

#### 工場生産イメージの書き込みツール {#factory-production-image-flashing-tool}

工場内で書き込みするバッチ画像の用途に使われています。

```text
RKTools\windows\FactoryTool-1.72.9.7z
```

#### userdata パーティションのデータビルド済みツール {#userdata-partition-data-prebuilt-tool}

ユーザデータパーティションの事前ビルドされたデータパッケージを作成するために使用されるツールです。

```text
RKTools\windows\OemTool_v1.3.rar
```

#### カメラIQツール {#camera-iq-tool}

ISPイメージエフェクトのデバッグに使用されます。

```text
external/camera_engine_rkaiq/rkisp2x_tuner
```

### システムデバッグ {#system-debugging}

#### ADBツール {#adb-tool}

#### 概要 {#overview}

ADB(Android Debug Bridge)は、Android SDKのツールで、AndroidシミュレータやAndroidデバイスを操作および管理できます。 主に機能は次のとおりです。デバイスシェル(コマンド・ライン)を実行し、コンピューターとデバイス間でのシミュレータまたはデバイスアップロード/ダウンロードファイルのポートマッピングを管理します。ローカル・apkをシミュレータまたはAndroidデバイスADBにインストールすると、「クライアント - サーバー」プログラムです。 通常、クライアントはPCであり、サーバーは実際のAndroidデバイスまたはシミュレータです。 ADBは、PCがAndroidデバイスに接続する方法に応じて2つのカテゴリに分けることができます:ネットワークADB:PCはケーブル/ワイヤレスネットワークを介してSTBデバイスに接続します。 USB ADB:PCはUSBケーブルを通してSTB装置に接続します。

##### USB の adb の使用 {#usb-adb-usage}

USB の adb の使用は、次の制限があります。USB OTG ポートのみをサポートしていません。同時に複数のクライアントをサポート (cmd ウィンドウ、eclipse など) サポートホストは 1 つのデバイスに接続しますが、複数のデバイスでは接続手順は以下の通りです。

1、既にAndroidシステムを実行しているデバイス、設定→開発者オプション→コンピュータに接続し、usbデバッグスイッチを有効にします。

2、PCはUSBケーブルを介してデバイスUSBのotgポートに接続し、コンピュータは下記のコマンドでAndroidデバイスと接続します。

```text
adb shell
```

3、コマンド「adbデバイス」を出力して、接続が成功しているかどうかを確認します。 デバイスシリアル番号が現れた場合、接続が成功します。

#### ADB は一般的にコマンドの詳述を使用されます {#adb-commonly-used-command-elaboration}

(1)デバイスの状態をチェック コンピュータに接続されているAndroidデバイスまたはシミュレータを確認します。

```text
adb devices
```

戻り結果は、シリアル番号またはIPとポート番号、PCに接続されたAndroidデバイスのステータスです。 (2) APKをインストールします デバイスに特定のAPKファイル:

```text
adb install <apk file path>
```

たとえば:

```text
adb install “F:\WishTV\WishTV.apk”
```

再インストールアプリケーション:

```text
adb install –r “F:\WishTV\WishTV.apk”
```

(3) APK完全アンインストールをアンインストールします。

```text
adb uninstall <package>
```

たとえば:

```text
adb uninstall com.wishtv
```

(4) rm を使用して、apk ファイルを削除します。

```text
adb shell rm <filepath>
```

たとえば:

```text
adb shell rm “system/app/WishTV.apk”
```

Note: "system/app" のディレクトリにある「WishTV.apk」ファイルを削除します。 (5)デバイスとシミュレータのシェルを入力 デバイスのシェル環境やシミュレータのシェル環境をエンテします。

```text
adb shell
```

(6)PCからデバイスにファイルをアップロード プッシュコマンドを使用して、PCからデバイスに任意のファイルまたはフォルダをアップロードできます。 一般的にローカルパスは、コンピュータとリモートパスが、ADBに接続された単一のボードデバイスを意味します。 adb push たとえば:

```text
adb push “F:\WishTV\WishTV.apk” “system/app”
```

注意: Androidシステムの「システム/アプリ」ディレクトリにローカル「WishTV.apk」ファイルをアップロードします。 (7)デバイスからPCにファイルをダウンロードする プルコマンドを使用して、デバイスからローカルコンピュータにファイルやフォルダをダウンロードできます。

```text
adb pull <remote path> <local path>
```

たとえば:

```text
adb pull system/app/Contacts.apk F:\
```

Note: Androidシステムの「システム/アプリ」ディレクトリからローカル「F:\」ディレクトリにファイルやフォルダをダウンロードします。 (8)バグレポートを実行して、adb bugreportコマンドはシステムによって生成されたすべてのエラーメッセージレポートを確認することができます。 コマンドは、Androidシステムのすべてのダンプsys、dumpstate、およびlogcat情報を表示します。 (9)デバイスシステム情報をチェックします。 デバイスシステム情報を確認するには、adbシェルの特定のコマンド。

```text
adb shell getprop
```

#### ログカットツール {#logcat-tool}

Android の logcat システムでは、システムデバッグ情報を記録し、確認する機能を提供します。 logcat は、さまざまなソフトウェアやシステムバッファから記録されるすべてのものです。 バッファは、Logcat でチェックして使用することができます。 ログカットは、デバッグプログラムで最も一般的に使用される関数です。 主にログカットを印刷することで実行状態を示す関数です。 ログカットの量が非常に大きいので、フィルタリングやその他の操作を行う必要があります。

##### Logcat コマンドの使用 {#logcat-command-usage}

logcat コマンドを使用して、システム logcat バッファの内容を確認します。基本形式:

```text
[adb] logcat [<option>] [<filter-spec>]
```

たとえば:

```text
adb shell
logcat
```

#### 一般的に使用される logcat フィルター方法 {#the-commonly-used-logcat-filter-method}

logcat の出力を制御するいくつかの方法: logcat の出力優先順位を例えば制御して下さい:

```text
adb shell
logcat *:W
```

注意: 警告の優先度が高いログカット情報を表示します。 logcat ラベルと出力優先度をたとえば制御します。

```text
adb shell
logcat ActivityManager:I MyApp:D *:S
```

注意: 上の「ActivityManager」と「Info」のラベル、上の「MyApp」のラベル、上にある「Debug」の優先事項を含むすべてのログカット情報をサポートします。 特定のラベルでログカットを出力するだけ たとえば:

```text
adb shell
logcat WishTV:* *:S
```

または

```text
adb shell
logcat –s WishTV
```

注意: WishTV のラベルで logcat を出力するだけです。 特定の優先度とラベルでログカットのみを出力します。

```text
adb shell
logcat WishTV:I *:S
```

注意: ログカットを優先してWishTVのラベルで出力するだけです。

#### 確率ツール {#procrank-tool}

Procrank は、Android でデバッグツールで、デバイスのシェル環境で実行され、プロセスのメモリスナップショットを効果的に観察するために使用しました。 以下を含むメモリ情報: VSS:仮想セットサイズ 仮想(共有libで使用されるメモリを含む)によって使用されるメモリサイズ RSS:Resident Set Size 実際に使用した物理メモリサイズ(共有libで使用されているメモリを含みます) PSS:Proportional Set size 実際に使用した物理メモリサイズ(比例して共有libで使用されるメモリを割り当てる) USS:Unique Set Size プロセスによってのみ使用される物理メモリ(共有されたメモリを含む) lib)注記:USSサイズは、プロセスによってのみ使用されるメモリサイズを表し、プロセスが殺された後に完全に回復されます。 VSS/RSS は共有ライブラリで使われるメモリを含んだので、単一プロセスのメモリ状態をチェックするのは役に立ちません。 PSSは、共有メモリが比率で割り当てられている後に特定の単一プロセスによって使用される共有メモリ状態です。

##### 確率の使用 {#use-procrank}

ターミナルがprocrank su の実行前にroot権限を持っていることを確認してください。コマンド形式:

```text
procrank [ -W ] [ -v | -r | -p | -u | -h ]
```

一般的に使用されるコマンドの指示: -v:order by VSS -r:order by RSS -p:order by PSS -u:order by USS -R:convert により、増加して順に[減少]メソッド-w: 作業セットの統計数のみを表示する -W:reset 作業セットの統計数 -h:help 例えば: メモリスナップショットを出力します。

```text
procrank
```

VSS の減少順序でメモリスナップショットを出力します。

```text
procrank –v
```

Procrank はデフォルトで PSS の注文で出力されます。

##### 特定のコンテンツ情報を検索する {#search-the-specific-content-information}

特定のプロセスのメモリステータスを表示するには、以下のコマンド形式を使用します。

```text
procrank | grep [cmdline | PID]
```

cmdline は、対象アプリケーション名を意味します。PID は、対象アプリケーションプロセスを意味します。 systemUIプロセスで使用されるメモリステータスを出力します。

```text
procrank | grep “com.android.systemui”
```

または:

```text
procrank  | grep 3396
```

##### プロセスメモリ状態をトレースする {#trace-the-process-memory-status}

メモリ使用状況をトレースすることで、プロセスにメモリリークがないか分析します。 スクリプトを使用して、プロセスメモリのスナップショットを継続的に出力し、このプロセスにメモリリークがある場合、USSセグメントと比較します。 例えば、com.android.systemui という名前のプロセスのアプリケーションメモリ使用量を出力して、漏れがあるかどうかを確認します。

1、スクリプトtest.shを書き込みます

```text
#!/bin/bash
while true;do
adb shell procrank | grep “com.android.systemui”
sleep 1
done
```

2、adbツールでデバイスに接続した後、スクリプトを実行します。: ./test.sh

#### Dumpsysツール {#dumpsys-tool}

Dumpsysツールは、Androidシステムでデバッグツールで、デバイスのシェル環境で実行され、システム内で実行されるサービスステータス情報を提供します。 実行サービスは、Androidのバインダーメカニズムにおけるサービスプロセスを意味します。 プリントを出力するdusysの条件:

1、既にサービスにロードしたサービスを ServiceManager にのみ印刷します。

2、サービスコードのダンプ機能が実装されていない場合は、情報出力は発生しません。

##### Dumpsysを使う {#use-dumpsys}

Dumpsysヘルプ機能:出力dympsysヘルプ情報を表示します。

```text
dumpsys  -help
```

Dumpsys Functionのサービス一覧を見る: 開発者は、デバッグに必要なサービス名に注意を払うことができます。

```text
dumpsys  -l
```

特定のサービス情報機能の出力:特定のサービスダンプ情報を出力して下さい。 フォーマット: dumpsys [servicename] たとえば、以下のコマンドを実行すれば、SurfaceFlinger のサービス情報が出力できます。

```text
dumpsys SurfaceFlinger
```

特定のサービスおよびアプリケーションプロセス情報を出力する機能:特定のサービスおよびアプリケーションプロセス情報を出力して下さい。 フォーマット: dumpsys [servicename] [application name] たとえば、コマンドの下のコマンドを実行して、meminfo という名前のサービスや com.android.systemui という名前のプロセスのメモリ情報を出力します。

```text
dumpsys meminfo com.android.systemui
```

※サービス名は、ケースの機密性で、フルサービス名を入力する必要があります。

#### 最終ログを有効にします {#last-log-enable}

dts ファイルに次の2つのノードを追加します。

```text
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

```text
- Check last log in the device
130|root@rk3399:/sys/fs/pstore # ls
dmesg-ramoops-0   Log saved after last kernel panic
pmsg-ramoops-0    Log of last user space, android log
ftrace-ramoops-0    Print function trace during some period
console-ramoops-0  kernel log when last_log was enabled last time, but only save
the log with higher priority than default log level
```

使用法:

```text
cat dmesg-ramoops-0
cat console-ramoops-0
logcat -L （pmsg-ramoops-0） pull out by logcat and parse
cat ftrace-ramoops-0
```

#### FIQモード {#fiq-mode}

シリアルポートを介して、デバイスがクラッシュしたり、スタックされたりしたときにシステムの状態をチェックするために、fiqコマンドを入力できます。 特定のコマンドは以下のようにします。

```text
127|console:/ $ fiq
debug>  help
FIQ Debugger commands:
 pc            PC status
 regs          Register dump
 allregs       Extended Register dump
 bt            Stack trace
 reboot [<c>]  Reboot with command <c>
 reset [<c>]   Hard reset with command <c>
 irqs          Interupt status
 kmsg          Kernel log
 version       Kernel version
 sleep         Allow sleep while in FIQ
 nosleep       Disable sleep while in FIQ
 console       Switch terminal to console
 cpu           Current CPU
 cpu <number>  Switch to CPU<number>
 ps            Process list
 sysrq         sysrq options
 sysrq <param> Execute sysrq with <param>
```

## 共通の問題 {#common-issues}

### 現在のカーネルバージョンとu-bootバージョンとは何ですか? {#what-is-current-kernel-version-and-u-boot-version}

Android 14.0 はカーネルバージョン 6.1 と、次の開発の U ボットブランチを使用します。

### 現在のSDKの対応するRKリリースバージョンを取得する方法 {#how-to-acquire-the-corresponding-rk-release-version-for-current-sdk}

Rockchip Android14.0 SDK には、AOSP ソースコードと RK 変更コードが含まれています。 RK は libs を .repo/manifests/include ディレクトリの下の xml に変更しました。 AOSP のデフォルト libs は .repo/manifests/default.xml です。 バージョン確認: RK の修正部分

```text
vim .repo/manifests/include/rk_checkout_from_aosp.xml
<project groups="pdk" name="platform/build" path="build/make" remote="rk"
revision="refs/tags/android-14.0-mid-rkr1">
```

平均 RK 版は android-14.0-mid-rkr1 AOSP 部分です

```text
vim .repo/manifests/default.xml
<default revision="refs/tags/android-14.0.0_r11"...>
```

OASP のバージョンは android-14.0.0_r11 です。必要に応じて、上記の 2 つのバージョン情報を提供します。 単一の lib の次のコマンドで直接タグ情報を取得できます。

```text
kernel-6.1$ git tag
android-14.0-mid-rkr1
```

RKバージョンはandroid-14.0-mid-rkrxxのフォーマットでインクリメンタルです。そのため、現在の最新タグはandroid-14.0-mid-rkr1です。

### RKがリリースした最新のSDKバージョンにローカルSDKが既に更新されているかどうかを確認する方法 {#how-to-confirm-if-local-sdk-is-already-updated-to-the-latest-sdk-version-released-by-rk}

RK SDKがリリースされると、.repo/manifests/commit/ディレクトリでバージョンに対応したコミット情報が送信されます。 お客様がSDKが完全に更新されたかどうか、またはコミット情報と比較することで確認することができます。 具体的には、以下が挙げられます。まず「対応するRKリリースバージョンを現在のSDKに取得する方法」の指示に従ってSDKのバージョンを確認します。 以下は、RKR6バージョンを例に紹介します。 ローカルコミット情報を保存するには、次のコマンドを使用します。

```text
.repo/repo/repo manifest -r -o release_manifest_rkr1_local.xml
```

release_manifest_rkr1_local.xml と .repo/manifests/commit/commit_release_rkr1.xml を比較すると、SDK コードが完全に更新されているか確認でき、また .repo/manifests/commit/commit_release_rkr1.xml は、RKR6 バージョンとともにリリースされたコミット情報です。

### ubootとカーネルロゴの写真を置き換える {#replace-uboot-and-kernel-logo-picture}

uboot とカーネルロゴは、ブート時に表示された最初のロゴ画像と第二のロゴ画像であり、製品要件に応じて変更することができます。 uboot ロゴソースファイル: カーネル-6.1/logo.bmp カーネルロゴソースファイル: カーネル-6.1/logo_kernel.bmp 写真を交換する必要がある場合は、同じ名前で bmp を置換し、再コンパイルカーネルを使用します。 コンパイルされたファイルは boot.img にあります。 注: ロゴ画像サイズは現在、8M、8、16、32bitのbmp形式のみに対応しています。

### 64ビットをサポートするAndroidシステムを変更する方法 {#how-to-modify-android-system-to-support-64-bit-only}

Android 14 製品は、GMS および EDLA を認証する 64 ビット システムをサポートするように構成する必要があります。 32 ビットはメモリ使用量を減らすためのものです。 詳細な変更は、次のようになります。(例としてrk3562_ugoをとってください) 製品ディレクトリのBoardConfig.mkで対応する構成を変更します。

```text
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

### 充電と低バッテリーのプレ充電を電源遮断 {#power-off-charging-and-low-battery-precharging}

充電と低バッテリーのプレ充電を電源遮断するには、以下に示すように、dts で設定できます。

```text
charge-animation {
                compatible = "rockchip,uboot-charge";
                rockchip,uboot-charge-on = <1>;
                rockchip,android-charge-on = <0>;
                rockchip,uboot-low-power-voltage = <3400>;
                rockchip,screen-on-voltage = <3500>;
                status = "okay";
        };
```

注意: ロックチップ、uboot-charge-on: uboot の電源オフ充電は、相互に排他的に排他的に、アンドロイドの電源オフ充電ロックチップ、アンドロイド充電オン: 充電オフアンドロイドの電源は、充電ロックチップ、uboot-low の電力電圧をオフする uboot の電源と相互に排他的です: 起動する低バッテリーのプレ充電のための電圧を設定します。 それは実際の条件に従って構成することができます ロックチップ、スクリーンオン電圧: パネルを軽くするために充電する低電池のための電圧を、それで形成することができます実際の条件に従って

### Uboot の充満ロゴのパッケージは取り替え、 {#uboot-charging-logo-package-and-replace}

ロゴパスを充電すると、ファイル名と同じファイルに直接置換でき、元のファイルと同じフォーマットになります。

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

uboot 充電が有効になっているのに、充電ロゴが無効になっているのは、resource.img に画像がパッケージされていないためです。 以下コマンドでパッケージできます。

```text
cd u-boot
./scripts/pack_resource.sh ../kernel-6.1/resource.img
cp resource.img ../kernel/resource.img
```

上記のコマンドを実行した後、uboot 充電ロゴはカーネルディレクトリの resource.img にパッケージされます。 resource.imgをboot.imgに再パッケージする必要があります。 ./mkiamge.sh をアンドロイドルートディレクトリで実行し、ロックデック/下で boot.img をフラッシュできます。

### HDMI 構成 {#hdmi-in-configuration}

デフォルトでは、SDK で機能のhdmiが無効になっています。 有効にする必要がある場合は、以下のように操作します。

```text
vim device/rockchip/rk3588/BoardConfig.mk
+BOARD_HDMI_IN_SUPPORT := true
```

### RM310 4Gの設定 {#rm310-4g-configuration}

デフォルトではSDKで4G機能を無効にします。 有効にする必要がある場合は、以下のように操作します。

```text
vim device/rockchip/common/BoardConfig.mk
#for rk 4g modem
-BOARD_HAS_RK_4G_MODEM ?= false
+BOARD_HAS_RK_4G_MODEM ?= true
```

### WIFIの睡眠方針構成 {#wifi-sleep-policy-configuration}

WIFI睡眠方針は、睡眠を切断する必要がある場合、接続を継続することです。次のことを参照してください。

```text
---
a/rk3566_rgo/overlay/frameworks/base/packages/SettingsProvider/res/values/defaul
ts.xml
+++
b/rk3566_rgo/overlay/frameworks/base/packages/SettingsProvider/res/values/defaul
ts.xml
@@ -24,5 +24,5 @@
        You can configure persist.wifi.sleep.delay.ms to delay closing wifi.
        The default is 15 minutes, 0 means that the wifi is turned off
        immediately after the screen is off. -->
-    <integer name="def_wifi_sleep_policy">2</integer>
+    <integer name="def_wifi_sleep_policy">0</integer>
      </resources>
```

### 回復回転構成 {#recovery-rotation-configuration}

0/90/180/270 度の回復回転を支えて下さい。 デフォルトで無効(0度を回転させる)。 回転構成は以下のように記述します。

```text
vim device/rockchip/common/BoardConfig.mk
#0:   ROTATION_NONE rotate 0 degree
#90:  ROTATION_RIGHT rotate 90 degrees
#180: ROTATION_DOWN rotate 180 degrees
#270: ROTATION_LEFT rotate 270 degrees
# For Recovery Rotation
TARGET_RECOVERY_DEFAULT_ROTATION ?= ROTATION_NONE
```

### アンドロイドの表面の回転 {#android-surface-rotation}

Androidシステム表示回転の場合、パラメータ0/90/180/270で次の設定を変更できます。

```text
# For Surface Flinger Rotation
SF_PRIMARY_DISPLAY_ORIENTATION ?= 0
```

### AOSPソースコードのリモートを置き換える {#replace-some-remote-of-aosp-source-code}

RKリリースコードをダウンロードするお客様は、比較的遅くなります。 AOSPのリモートを国内ミラーソース、またはGoogleミラーの外部顧客のためのソースに変更して、ダウンロード速度を向上させることができます。 詳細な方法は、リポジトリの初期化(またはベースパッケージのアンパック)を実行した後、.repo/manifests/remote.xmlを変更します。 AOSPのリモートフェッチを切り替える

```text
< remote name="aosp" fetch="./" review="https://10.10.10.29" />
```

日本国内のお客様向け:(以下、テスヒン大学のミラーソースを例にとります。) 他国内ミラーのソースに変えることができます

```text
< remote name="aosp" fetch="https://aosp.tuna.tsinghua.edu.cn" />;
```

外国人向け:(Googleミラーソース)

```text
< remote name="aosp" fetch="https://android.googlesource.com" />
```

### データ領域の読み取りと書き込み性能の最適化 {#data-area-read-and-write-performance-optimization}

バッテリーのデバイスでは、ストレージ読み取り/書き込み速度とパフォーマンスを向上させるためにfstabのデータパーティションのマウントパラメータに「fsync_mode=nobarrier」を追加することをお勧めします。 バッテリーを使わずにデバイスにデータダメージを与えるパラメータです。 そのため、電池なしでデバイスにこのパラメータを追加することはお勧めできません。 以下のように変更されたパッチ:

```text
cd device/rockchip/common

diff --git a/scripts/fstab_tools/fstab.in b/scripts/fstab_tools/fstab.in
index 2ec6c265..c890cc84 100755
--- a/scripts/fstab_tools/fstab.in
+++ b/scripts/fstab_tools/fstab.in
@@ -23,6 +23,6 @@ ${_block_prefix}odm     /odm      ext4 ro,barrier=1
${_flags},first_stage_mount
 # For sdmmc
 /devices/platform/${_sdmmc_device}/mmc_host*        auto  auto    defaults
   voldmanaged=sdcard1:auto
 #  Full disk encryption has less effect on rk3326, so default to enable this.
-/dev/block/by-name/userdata /data f2fs
noatime,nosuid,nodev,discard,reserve_root=32768,resgid=1065
latemount,wait,check,fileencryption=aes-256-xts:aes-256-
cts:v2+inlinecrypt_optimized,keydirectory=/metadata/vold/metadata_encryption,quo
ta,formattable,reservedsize=128M,checkpoint=fs
+/dev/block/by-name/userdata /data f2fs
noatime,nosuid,nodev,discard,reserve_root=32768,resgid=1065,fsync_mode=nobarrier
latemount,wait,check,fileencryption=aes-256-xts:aes-256-
cts:v2+inlinecrypt_optimized,keydirectory=/metadata/vold/metadata_encryption,quo
ta,formattable,reservedsize=128M,checkpoint=fs
 # for ext4
 #/dev/block/by-name/userdata    /data      ext4
discard,noatime,nosuid,nodev,noauto_da_alloc,data=ordered,user_xattr,barrier=1
latemount,wait,formattable,check,fileencryption=software,quota,reservedsize=128M
,checkpoint=block
diff --git a/scripts/fstab_tools/fstab_go.in b/scripts/fstab_tools/fstab_go.in
index 582557f2..05c7653c 100755
```

```text
--- a/scripts/fstab_tools/fstab_go.in
+++ b/scripts/fstab_tools/fstab_go.in
@@ -17,6 +17,6 @@ ${_block_prefix}odm     /odm      ext4 ro,barrier=1
${_flags},first_stage_mount
 # For sdmmc
 /devices/platform/${_sdmmc_device}/mmc_host*        auto  auto    defaults
   voldmanaged=sdcard1:auto
 #  Full disk encryption has less effect on rk3326, so default to enable this.
-/dev/block/by-name/userdata /data f2fs
noatime,nosuid,nodev,discard,reserve_root=32768,resgid=1065
latemount,wait,check,fileencryption=aes-256-xts:aes-256-
cts:v2+inlinecrypt_optimized,keydirectory=/metadata/vold/metadata_encryption,quo
ta,formattable,reservedsize=128M,checkpoint=fs
+/dev/block/by-name/userdata /data f2fs
noatime,nosuid,nodev,discard,reserve_root=32768,resgid=1065i,fsync_mode=nobarrie
r latemount,wait,check,fileencryption=aes-256-xts:aes-256-
cts:v2+inlinecrypt_optimized,keydirectory=/metadata/vold/metadata_encryption,quo
ta,formattable,reservedsize=128M,checkpoint=fs
 # for ext4
 #/dev/block/by-name/userdata    /data      ext4
discard,noatime,nosuid,nodev,noauto_da_alloc,data=ordered,user_xattr,barrier=1
latemount,wait,formattable,check,fileencryption=software,quota,reservedsize=128M
,checkpoint=block
```

### ユーザデータパーティションファイルシステムをEXT4に変更 {#change-userdata-partition-file-system-to-ext4}

データパーティションのデフォルトファイルシステムは f2fs です。 異常な電力ダウン後にデータ損失のリスクを減らすことができるので、バッテリーなしで製品のためにext4にデータパーティションのファイルシステムを変更することをお勧めします。 変更方法は、以下の通りです。例えば、rk3566_r を 取ります:

```text
device/rockchip/common$ git diff
diff --git a/scripts/fstab_tools/fstab.in b/scripts/fstab_tools/fstab.in
index 6e78b00..a658332 100755
--- a/scripts/fstab_tools/fstab.in
+++ b/scripts/fstab_tools/fstab.in
@@ -20,6 +20,6 @@ ${_block_prefix}system_ext /system_ext  ext4 ro,barrier=1
${_flags},first_stage_
 # For sdmmc
 /devices/platform/${_sdmmc_device}/mmc_host*        auto  auto    defaults
   voldmanaged=sdcard1:auto
 #  Full disk encryption has less effect on rk3326, so default to enable this.
-/dev/block/by-name/userdata /data f2fs
noatime,nosuid,nodev,discard,reserve_root=32768,resgid=1065
latemount,wait,check,fileencryption=aes-256-xts:aes-256-
cts:v2+inlinecrypt_optimized,quota,formattable,reservedsize=128M,checkpoint=fs
+#/dev/block/by-name/userdata /data f2fs
noatime,nosuid,nodev,discard,reserve_root=32768,resgid=1065
latemount,wait,check,fileencryption=aes-256-xts:aes-256-
cts:v2+inlinecrypt_optimized,quota,formattable,reservedsize=128M,checkpoint=fs
 # for ext4
-#/dev/block/by-name/userdata    /data      ext4
discard,noatime,nosuid,nodev,noauto_da_alloc,data=ordered,user_xattr,barrier=1
latemount,wait,formattable,check,fileencryption=software,quota,reservedsize=128M
,checkpoint=block
```

```text
+/dev/block/by-name/userdata    /data      ext4
discard,noatime,nosuid,nodev,noauto_da_alloc,data=ordered,user_xattr,barrier=1
latemount,wait,formattable,check,fileencryption=software,quota,reservedsize=128M
,checkpoint=block
```

```text
device/rockchip/rk356x$ git diff
diff --git a/rk3566_r/recovery.fstab b/rk3566_r/recovery.fstab
index 7532217..cf789ac 100755
--- a/rk3566_r/recovery.fstab
+++ b/rk3566_r/recovery.fstab
@@ -7,7 +7,7 @@
 /dev/block/by-name/odm                   /odm                 ext4
defaults                  defaults
 /dev/block/by-name/cache                 /cache               ext4
defaults                  defaults
 /dev/block/by-name/metadata              /metadata            ext4
defaults                  defaults
-/dev/block/by-name/userdata              /data                f2fs
defaults                  defaults
+/dev/block/by-name/userdata              /data                ext4
defaults                  defaults
 /dev/block/by-name/cust                  /cust                ext4
defaults                  defaults
 /dev/block/by-name/custom                /custom              ext4
defaults                  defaults
 /dev/block/by-name/radical_update        /radical_update      ext4
defaults                  defaults
```

### オン/オフのアニメーションとトーンの電源を変更 {#modify-power-onoff-animation-and-tones}

参照文書:

```text
RKDocs\android\Rockchip_Introduction_Android_Power_On_Off_Animation_and_Tone_Cus
tomization_CN&EN.pdf
```

### APPのパフォーマンス モードの設定 {#app-performance-mode-setting}

ファイルの構成:デバイス/ロックチップ/ rk3xxx/のpackage_performance.xml。 ノードでパフォーマンスモードを使用する必要があるパッケージ名を追加します。(aaptダンプバッギング(file_path.apk)を使用してパッケージ名を取得)

```text
< app package="package name" mode="whether to enable the acceleration, 1 for
enable, 0 for disable"/>
```

以下に例を挙げて、atututu を以下のようにします。

```text
< app package="com.antutu.ABenchMark"mode="1"/>
< app package="com.antutu.benchmark.full"mode="1"\/>
< app package="com.antutu.benchmark.full"mode="1"\/>
```

コンパイル時にファイルをイメージにパッケージします。

### GPU関連の問題のデバッグ方法 {#debugging-method-of-gpu-related-issues}

下記の書類を参照する問題の初期デバッグを行うことができます。

```text
RKDocs\android\Rockchip_User_Guide_Dr.G_CN&EN.pdf
```

### OTPおよびヒューズの指示 {#otp-and-efuse-instruction}

OTP サポートチップセット RK3326 PX30 RK3566 RK3568 RK3588 RK3568S EFUSEサポートチップセット RK3288 RK3368 RK3399 イメージの署名およびotp/efuseの書き込みのための文書を参照して下さい:

```text
RKDocs\common\security\Rockchip-Secure-Boot-Application-Note-V1.9.pdf
```

### デバイスの OTP/EFUSE が既にフラッシュされているか、または未だかどうかをコードから判断する方法 {#how-to-judge-from-the-code-whether-otpefuse-of-the-device-is-already-flashed-or-not}

OTP/EFUSEのステータスは、カーネルのcmdlineとfuse.programmedをcmdlineで送信し、OTP/EFUSEの状態をマークします。 詳細は次のようにします。 "fuse.programmed=1": ソフトウェアイメージパッケージは、既にセキュアブートとハードウェアデバイスのefuse/otpによって署名されています。 "fuse.programmed=0": ソフトウェアイメージパッケージは、すでに安全なブートによって署名されていますが、ハードウェアデバイスのefuse/otpはフラッシュされていません。 cmdlineでfuse.programmedはありません。ソフトウェアイメージパッケージは、セキュアブートによって署名されていません。 (ミニローダーはトランジットしません)、またはミニローダーは伝送をサポートするのに古いです。

### 有効/無効セリヌ {#enabledisable-selinux}

有効にするために、次の変更、無効化するfalse、trueを参照してください

```text
device/rockchip/common$
--- a/BoardConfig.mk
+++ b/BoardConfig.mk
@@ -67,7 +67,7 @@ endif

 # Enable android verified boot 2.0
 BOARD_AVB_ENABLE ?= false
-BOARD_SELINUX_ENFORCING ?= false
+BOARD_SELINUX_ENFORCING ?= true
```

### 警告 “デバイスに内部の問題があります。” 起動後にポップアップ {#warning-theres-an-internal-problem-with-your-device-pops-up-after-boot-up}

警告をポップアップする2つの理由があります。

1. 画像の不一致、システム/ブーム/ベンダーの指紋は一貫していません。

2. IOデバッグをサポートする設定でデバイスを有効にします。 この問題は、ドキュメントの前のコンパイルカーネルコマンドを使用して解決できます。

3. 上記の2つの理由にかかわらず、IOデバッグプロジェクトについては、警告を排除するために、次のパッチを直接マージしてください。

```text
diff --git
a/services/core/java/com/android/server/wm/ActivityTaskManagerService.java
b/services/core/java/com/android/server/wm/ActivityTaskManagerService.java
index 595c340..d4e495a 100644
---
a/services/core/java/com/android/server/wm/ActivityTaskManagerService.java
+++
b/services/core/java/com/android/server/wm/ActivityTaskManagerService.java
@@ -6555,7 +6555,7 @@ public class ActivityTaskManagerService extends
IActivityTaskManager.Stub {
                 } catch (RemoteException e) {
                 }

-                if (!Build.isBuildConsistent()) {
+                if (0 && !Build.isBuildConsistent()) {
                     Slog.e(TAG, "Build fingerprint is not consistent, warning
user");
                     mUiHandler.post(() -> {
                         if (mShowDialogs) {
```

### 設定で Ethernet の設定オプションを有効にする方法 {#how-to-enable-the-setting-options-for-ethernet-in-settings}

システム設定の Ethernet 設定のデフォルトオプションはありません。 プロジェクトの Ethernet が必要な場合は、以下のように変更できます。

```text
  --- a/BoardConfig.mk
+++ b/BoardConfig.mk
@@ -146,3 +146,6 @@ endif
 ifeq ($(strip $(BOARD_USES_AB_IMAGE)), true)
 DEVICE_MANIFEST_FILE :=
device/rockchip/$(TARGET_BOARD_PLATFORM)/manifest_ab.xml
 endif

+# for ethernet
+BOARD_HS_ETHERNET := true
```

### AVBとセキュリティブートについて {#about-avb-and-security-boot}

AVB およびセキュリティー ブート関連の指示と構成については、ドキュメントを参照することができます。

```text
RKDocs/common/security/RK356X_SecurityBoot_And_AVB_instructions_CN.pdf
```

### IO コマンドは使えません {#cannot-use-io-commands}

IO コマンドはデフォルトで無効な DEVMEM に依存しているため、デフォルトでは IO を使えません。 デバッグ用にIOコマンドを使用する必要がある場合は、以下のように変更できます。

```text
wlq@ubuntu:~/rk3562_Android14.0/$ vim mkcombinedroot/configs/android-14.config
```

GO のプロダットのために、変更する必要があります:

```text
wlq@ubuntu:~/rk3562_Android14.0$ vim mkcombinedroot/configs/android-14-go.config
```

次の行を削除します。

```text
# CONFIG_DEVMEM is not set
```

Android をコンパイルしたい場合、次のコードを変更する必要があります。

```text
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
diff --git a/u/android-6.1/android-base.config b/u/android-6.1/android-
base.config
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

### SNコマンドルール {#the-sn-command-rules}

SNは文字で始まり、14バイト以上でなければなりません。

### カーネルコンパイル時にLZ4の失敗 {#failer-about-lz4-when-kernel-compiling}

カーネルコンパイルは、以下のように失敗ログを強制します:

![元の技術的な図8](/docs/rockchip-rk3576-android14-sdk/assets/en-p050-figure-01.webp)

問題: システムのLZ4版は余りに低いです、そしてバージョン1.8.3以上は要求されます

```text
wlq@ubuntu:~$ lz4 -v
*** LZ4 command line interface 64-bits v1.8.3, by Yann Collet ***
refusing to read from a console
```

ソリューション: Android でコンパイルした LZ4 をコピーして、システムの LZ4 をオーバーライドします。

```text
sudo cp out/host/linux-x86/bin/lz4 /usr/bin/lz4
```

### アンドロイドSamba機能 {#android-samba-function}

参照ファイル

```text
RKDocs/android/Rockchip_Introduction_Android_Samba_CN.pdf
```

### NFS ブート {#nfs-boot}

ドキュメントとパッチを参照してください。

```text
RKDocs/android/patches/customized_functions/nfs_boot_patch_v1.1.0.zip
```

### RK3528 DDR 4BITの積込み機を更新して下さい {#update-rk3528-ddr-4bit-loader}

```text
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

### 多スクリーン表示および接触 {#multi-screen-display-and-touch}

参照文書

```text
RKDocs\android\patches\customized_functions/Android11异显开发说明.zip
```

### 別のスクリーンの異なった音 {#different-screen-different-sound}

参照文書

```text
RKDocs/android/patches/customized_functions/Dual_Audio_v1.0.zip
```

## APPENDIX コンパイルと開発環境設定 {#appendix-a-compiling-and-development-environment-setup}

### ビルド環境の初期化 {#initializing-a-build-environment}

このセクションでは、ローカルの作業環境を設定してAndroidソースファイルをビルドする方法について説明します。 Linux や Mac OS を使用する必要があります。Windows でビルドするは現在サポートされていません。 コードレビューとコード更新プロセス全体の概要については、パッチのライフを参照してください。 注意: このサイトのすべてのコマンドは、ファイル内の出力またはエントリからそれらを区別するためにドル記号($)によって優先されます。 クリックして、各コマンドボックスの右上にある機能をコピーして、ドルサインなしですべての行をコピーするか、各行をトリプルクリックして、ドルサインなしで個別にコピーすることができます。

### 支店を選ぶ {#choosing-a-branch}

ビルド環境の要件は、コンパイルするソースコードのバージョンで決定されます。 利用可能なブランチの完全なリストについては、ビルド番号を参照してください。 また、リポジトリを初期化する際にブランチの仕様を省略するだけで、最新のソースコード(マスターと呼ばれる)をダウンロードしてビルドすることもできます。 ブランチを選択した後、ビルド環境の設定に以下の手順に従ってください。

### Linuxビルド環境の設定 {#setting-up-a-linux-build-environment}

マスターを含む全てのブランチにこれらの指示が適用されます。 Android ビルドは、Ubuntu LTS (14.04) および Debian テストの最新バージョンに家でテストされています。 他のほとんどのディストリビューションには、必要なビルドツールが使用可能である必要があります。 Gingerbread(2.3x)と、マスターブランチを含む新しいバージョンでは、64ビット環境が必要です。 旧バージョンは32ビットシステムでコンパイルできます。 注: ハードウェアおよびソフトウェア要件の完全なリストの要件を参照してください。次に、以下の Ubuntu および Mac OS の詳細な手順に従ってください。

### JDKのインストール {#installing-the-jdk}

Android オープンソースプロジェクト(AOSP)のAndroidのマスターブランチには、ビルド済み/jdk/ の下の OpenJDK の既定バージョンが付属しているため、追加のインストールは必要ありません。 旧バージョンのAndroidは、JDKの別のインストールが必要です。 Ubuntu では OpenJDK を使用します。 詳細なバージョンと手順については、JDK の要件を参照してください。 Ubuntu >= 15.04 の場合、次のコマンドを実行します。

```text
sudo apt-get update
sudo apt-get install openjdk-8-jdk
```

Ubuntu LTS 14.04 では、Ubuntu 14.04 用の OpenJDK 8 パッケージがサポートされています。 Ubuntu 15.04 OpenJDK 8パッケージは、Ubuntu 14.04で正常に使用されました。 新規パッケージバージョン(15.10, 16.04 のものなど)は、以下の手順で14.04 では動作しないと見つかりました。

1. 古いreleases.ubuntu.com から 64 ビットアーキテクチャの .deb パッケージをダウンロード:

```text
openjdk-8-jre-headless_8u45-b14-1_amd64.deb with SHA256
0f5aba8db39088283b51e00054813063173a4d8809f70033976f83e214ab56c0
openjdk-8-jre_8u45-b14-1_amd64.deb with SHA256
9ef76c4562d39432b69baf6c18f199707c5c56a5b4566847df908b7d74e15849
openjdk-8-jdk_8u45-b14-1_amd64.deb with SHA256
6e47215cf6205aa829e6a0a64985075bd29d1f428a4006a80c9db371c2fc3c4c
```

2. オプションで、上記の各パッケージにリストされているSHA256文字列に対してダウンロードしたファイルのチェックサムを確認します。 例えば、sha256sum ツールを使って:

```text
sha256sum {downloaded.deb file}
```

3. パッケージをインストールします。

```text
sudo apt-get update
```

dpkg を実行して、ダウンロードした .deb ファイルごとに実行します。 不足している依存関係のためにエラーが発生する可能性があります。

```text
sudo dpkg -i {downloaded.deb file}
```

欠損の依存関係を修正するには:

```text
sudo apt-get -f install
```

デフォルトJavaバージョンを更新 - オプションで、Ubuntuバージョンでは、実行中のJavaバージョンをアップデートします。

```text
sudo update-alternatives --config javasudo update-alternatives --config javac
```

Note: もしビルド中に、Java 用のバージョンエラーが発生しているのであれば、Wrong Java バージョンが原因と解決策を調べるを参照してください。 必要なパッケージをインストール (Ubuntu 14.04) あなたは、Ubuntuの64ビット版が必要になります. Ubuntu 14.04 が推奨されます。

```text
sudo apt-get install git-core gnupg flex bison gperf build-essential zip curl
zlib1g-dev gcc-multilib g++-multilib libc6-dev-i386 lib32ncurses5-dev x11proto-
core-dev libx11-dev lib32z-dev ccache libgl1-mesa-dev libxml2-utils xsltproc
unzip python-pyelftools python3-pyelftools device-tree-compiler libfdt-dev
libfdt1
```

Note: python-networkxパッケージをインストールして、ポリシー解析用のSELinuxツールを使用するには Note: LDAP を使って、ART ホストのテストを実行したい場合は、libnsss:i386 パッケージをインストールします。

### USBアクセスの設定 {#configuring-usb-access}

GNU/linux システム(およびUbuntuシステムの下)では、通常のユーザーはデフォルトでUSBデバイスに直接アクセスできません。 そのようなアクセスを許可するために、システムを設定する必要があります。 推奨される方法は、 /etc/udev/rules.d/51-android.rules (rootユーザとして) ファイルを作成し、次の行をコピーすることです。 USB経由で携帯電話にアクセスする権限を持つユーザーの実際のユーザー名に置き換えてください。

```text
# adb protocol on passion (Rockchip products)
SUBSYSTEM=="usb", ATTR{idVendor}=="2207", ATTR{idProduct}=="0010", MODE="0600",
OWNER="<username>"
```

デバイスが差し込まれる次回のルールは、新しいルールが有効になります。 そのため、デバイスを解凍し、コンピュータに差し込む必要がある場合があります。 これは、両方のUbuntu Hardy Heron (8.04.x LTS)とLucid Lynx (10.04.x LTS)で動作することが知られています。 その他のバージョンの Ubuntu または GNU/linux の他のバージョンでは、異なる設定が必要な場合があります。 参照: http://source.android.com/source/initializing.html

## APPENDIX B SSH 公開鍵操作手順 {#appendix-b-ssh-public-key-operation-instruction}

### APPENDIX B-1 SSH 公開鍵生成 {#appendix-b-1-ssh-public-key-generation}

生成するコマンドは以下のコマンドを使用します。

```text
ssh-keygen -t rsa -C "user@host"
```

ユーザ名をメールアドレスに置き換えてください。

![元の技術的な図9](/docs/rockchip-rk3576-android14-sdk/assets/en-p054-figure-01.webp)

コマンドが正常に実行された後、ディレクトリ内のキーファイルを生成します。

![元の技術的な図10](/docs/rockchip-rk3576-android14-sdk/assets/en-p054-figure-02.webp)

生成された秘密鍵ファイルid_rsaとパスワードは慎重に保存し、id_rsa.pubをSDKリリースサーバ管理者にメールを通すようにしてください。

### APPENDIX B-2 キーチェーンを使用してキーを管理 {#appendix-b-2-use-key-chain-to-manage-the-key}

シンプルなツールキーホルダーを使ってキーを管理します。 詳細な使用方法は、次の通りです。

1. キーホルダーソフトウェアパッケージをインストールします。

```text
$sudo aptitude install keychain
```

2. キーを使用するように設定します。

```text
$vim ~/.bashrc
```

次のコマンドを追加します。

```text
eval `keychain --eval ~/.ssh/id_rsa`
```

その中で、id_rsaは秘密鍵のファイル名です。 上記のように設定した後、コンソールで再度ログインすると、パスワードを入力するプロンプトが表示されます。 鍵を生成するために使用したパスワードを入力するだけ。 ほか、 sudo や root ユーザで 対処方法が明確にわからない場合は、 sudo や root ユーザ を使って sudo を 使わずに してください。

それ以外の場合、権限とキー管理の問題が発生します。

### APPENDIX B-3 複数のデバイスは同じsshパブリックキーを使用します {#appendix-b-3-multiple-devices-use-the-same-ssh-public-key}

異なるデバイスで使用するには、ssh プライベートキーファイルをid_rsaをターゲットデバイス「~/.ssh/id_rsa」にコピーできます。 間違った秘密鍵を使うとヒントの下が現れます。 正しい秘密鍵に交換してください。

![元の技術的な図11](/docs/rockchip-rk3576-android14-sdk/assets/en-p055-figure-01.webp)

正しい秘密鍵を追加した後、以下の画像のように示すコードをクローンするためにgitを使うことができます。

![元の技術的な図12](/docs/rockchip-rk3576-android14-sdk/assets/en-p055-figure-02.png)

以下は、ssh プライベートキーを追加するときにエラーが発生する可能性があります。

```text
Agent admitted failture to sign using the key
```

コンソールで次のコマンドを入力すると、そのコマンドが修正できます。

```text
ssh-add ~/.ssh/id_rsa
```

### APPENDIX B-4 スイッチ 1 つの装置上の別のsshの公共のキー {#appendix-b-4-switch-different-ssh-public-keys-on-one-device}

ssh の設定には、ssh_config ドキュメントを参照できます。

```text
~$ man ssh_config
```

![元の技術的な図13](/docs/rockchip-rk3576-android14-sdk/assets/en-p056-figure-01.webp)

ssh を現在のユーザに設定するために、以下のコマンドを使用します。

```text
~$ cp /etc/ssh/ssh_config ~/.ssh/config
~$ vi .ssh/config
```

以下に示すように、証明書の秘密鍵として別のディレクトリのsshファイル「~/.ssh1/id_rsa」を識別して下さい。 このようにして、異なるキーを切り替えることができます。

![元の技術的な図14](/docs/rockchip-rk3576-android14-sdk/assets/en-p056-figure-02.webp)

### APPENDIX B-5 主要権限管理 {#appendix-b-5-key-authority-management}

サーバは、ダウンロード時間、IPなどの情報を含む特定のキーのリアルタイムモニターを使用できます。 異常な場合が見つかった場合は、対応する鍵のダウンロード権限を禁止します。 鍵の入力は、必ず秘密鍵のファイルへお読み下さい。 第三者に再承認しないでください。

### APPENDIX B-6 ジット権限申請書の指示 {#appendix-b-6-git-authority-application-instruction}

上記に示すように公開鍵を生成し、SDK 出版社の認証チャネルでコードダウンロード権限を付与します。 公開鍵のみを提出し、秘密鍵やパスフレーズは絶対にありません。

## ソースの違いと使用前にチェック {#source-differences-and-checks-before-use}

どちらのソースもV1.0.0、Android 14 RKR4リリースコンテキストで。 中国語の文書 789 に 53 ページ; 英語の文書 790 に 57 があります。 技術的な体、FAQ、A/Bの付録は保持されます。 中国語は中国語のソース図を使用しています。英語、ロシア語、ドイツ語は英語のソース図を使用し、元のUIラベルは変更されていません。

- 中国の同期/マージ例では、`android-14.0-mid-rkr4`を使用します。英語は引き続き`android-14.0-mid-rkr1`を使用し、異なるタグ履歴出力を使用します。 中国語のRKR4コマンドは以下に供給されます。 後でFAQは、RKR1/RKR6の説明とファイル名をミックスします。これらの例は、SDKの混合リリースを正当化しません。
- 中国語ランチの説明では、デフォルト DTS `rk3576-evb1-v10.dts` を指定し、英語で省略します。 中国語ビルドは、`lunch rk3576_u-userdebug`で終了します。英語は関連しない`lunch rk3588_t-userdebug`を保持しています。 中国語の結合例は`./build.sh -UKAup`です;テーブルは`./build.sh -AUCKu`を別に使用します。 リリーススクリプトに対して、ケースに敏感なオプションを確認してください。
- 中国語はGKIがデフォルトで無効になっていると明示的に述べています。そのパッチは`BOARD_BUILD_GKI := false`から`true`に変わり、GKIが自動的にA / Bを有効にします。 英語は同じパッチを持っていますが、偽の不満を記述します A/B. 偽物は有効設定ではありません。 中国語 super.img には、odm、ベンダー、システム、製品、system_ext が含まれます。英語は最初の 3 つだけのリストです。 実際の製品パーティションの設定を確認してください。
- 32ビットのサポートを外すために、中国語は`rk3576_u/BoardConfig.mk`をパッチで運びます。英語は`rk3562_ugo/BoardConfig.mk`および`rk3562-rk817-tablet-v10`を保持します。 元の例は保持され、中国RK3576パッチは次供給されます。 RK3562パスをRK3576に盲目的に適用しないで下さい。
- 英語では、RK3568SをOTPサポートリストに追加します。 ネザーリストがRK3576サポートを確立しました。 trust.img RK3566/RK3568 例外は同様に RK3576 の主張ではないです。 ramdis は、ソースです。 boot-debug.img 行は、実際のデバッグイメージを「この boot.img」と呼びます。
- `logcat ActivityManager:I MyApp:D *:S`は、指定されたまたはより高い優先順位と沈黙でそれらのタグだけを認めます。 これらのタグは除外しません。 `WishTV:I`には、私は一人ではいない、Iとより高い優先順位が含まれています。 ADB シングルクライアント/単一ホストの記述は、ユニバーサルプロトコルの制限ではなく、ソース使用モデルです。
- ソース`mkiamge.sh`、Android_T/Android_U、`@android_t`/`@android_u`および古い枝のラベルは頁岩の例かもしれません。 実際のSDKをチェックし、識別子がサイレントに書き込まれていないことを確認してください。 互換性警告を抑制することは、互換性のないイメージを解決しません。
- Appendix AのUbuntu 14.04、OpenJDK 8とマスターの指示は、現在のAndroid 14環境の推奨事項ではなく、歴史上流素材です。 SDK本体と実際のリリース要件に従ってください。 F2FS `fsync_mode=nobarrier`は、バッテリーでも電源異常のデータの損失を危険にさらします。 EXT4は、絶対的な電源損失保証ではありません。
- 書き込み、再発および工場出荷時リセットはデータを消去できます。 バックアップしてボード、画像、パーティションテーブルを確認します。 OTP/eFuse の書き込みは不可逆にすることができます。 SSH の秘密鍵のコピー、authorized_keys および許可例は、許可された環境のみのためです。既存の認証ファイルを削除したり、秘密鍵/パスワードを開示したりしないでください。 ダウンロード権限の公開鍵のみを提出してください。


### 中国語ベースラインの補足:RKR4は結合し、RK3576 64ビット構成します {#chinese-baseline-supplement-rkr4-merge-and-rk3576-64-bit-configuration}

```text
git merge android-14.0-mid-rkr4
```

```diff
diff --git a/rk3576_u/BoardConfig.mk b/rk3576_u/BoardConfig.mk
index c06433e..dc9cc50 100644
--- a/rk3576_u/BoardConfig.mk
+++ b/rk3576_u/BoardConfig.mk
@@ -18,3 +18,11 @@ PRODUCT_KERNEL_DTS := rk3576-evb1-v10
 CAMERA_SUPPORT_AUTOFOCUS := true
 BOARD_BUILD_GKI := true
 include device/rockchip/rk3576/rk3576_u/BoardConfig.mk
+
+DEVICE_IS_64BIT_ONLY := true
+
+TARGET_2ND_ARCH :=
+TARGET_2ND_ARCH_VARIANT :=
+TARGET_2ND_CPU_ABI :=
+TARGET_2ND_CPU_ABI2 :=
+TARGET_2ND_CPU_VARIANT :=
```

正式な文書: [Rockchip](https://www.rock-chips.com/)・[Android](https://source.android.com/)・[ArmSoM](https://docs.armsom.org/)

{% endraw %}
