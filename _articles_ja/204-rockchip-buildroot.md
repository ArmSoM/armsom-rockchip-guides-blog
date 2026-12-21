---
title: Rockchipビルドルート開発者ガイド
description: Rockchipビルドルート開発者ガイド — V1.0.0
excerpt: Rockchipビルドルート開発者ガイド
translation_key: 204-rockchip-buildroot
slug: 204-rockchip-buildroot
lang: ja
date: '2026-10-26'
author: ArmSoM 編集部 · Rockchip 資料に基づく
category: linux
products: []
tags:
- ArmSoM
- Rockchip
- ビルドルート
- Linux
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

# Rockchipビルドルート開発者ガイド

ArmSoMプラットフォーム参照、V1.0.0 ソース。 これは、上流Buildroot/Weston またはすべての ArmSoM ボードで同じ拡張子を保証するものではなく、カスタマイズされた Rockchip Buildroot SDK をカバーしています。 実際の SoC、ボード、SDK/BSP、カーネル、表示、入力ハードウェアにマッチします。 ソースはカーネルバージョンをリストしません。 例はArmSoM測定ではなく、コマンドやハードウェアテストが実行されていない。

ソースは V1.0.0 で、全 16 章が保持されます。 ZHは3つの中国図を使用します;EN/RU/DEは3つの英語図を使用します。 SDK はサポートテーブルの Buildroot 年との間の日付が矛盾して保存されます。 §4.1 uClibc-onlyステートメントは、歴史あるソースのワーディングです。実際のSDKを確認してください。 §6エクスポート例は、割り当てが一致している記号を欠いています。 準備が整ったコマンドではなく、ソースの問題として保持されます。 §8はfoo-barbooとfoo-bar_booをミックスします。 §14.7には出力が含まれています:eDP-1::rotate180 二重コロン付き。 実際のパーサから保存して確認します。

Buildrootは、完全な埋め込まれたLinuxシステムのクロスコンパイルを自動化します。 Rockchipは、チップBSPの設定、ハードウェアアクセラレーションの設定、二次開発用のサードパーティパッケージを統合しています。 以下のことは、ArmSoMサポートのコミットメントではなく、ソースのサポート行列です。

| ビルドルートバージョン | SDKリリース日(source) | ソース検証済みのチップ |
| --- | --- | --- |
| 2021.11 | 2018-06-20 | RK3588, RK356X, RK3399, RK3326/PX30/RK3358, RK3308, RK3399, RK3288, RK312X, RK3036 |
| 2018.02 | 2022-01-15 | RK356X, RK3399, RK3326/PX30/RK3358, RK3308, RK3399, RK3288, RK312X, RK3036, RK3399PRO, RK1808, RK1806, RV1126/RV1109, RK3328 |

## 1. . Buildroot サードパーティパッケージ ダウンロードメカニズム {#1-buildroot-third-party-package-download-mechanism}

SDK は、Buildroot サードパーティパッケージのダウンロードメカニズムを統合し、お客様の効果的なダウンロードを保証します。 より柔軟な仕組みを採用し、元のdlに基づいてアーカイブディレクトリを追加し、サードパーティ製パッケージを事前保存しました。 Googleに接続できない場合は、国内のkgithubミラーを使用して切り替えて、mkスクリプトで指定されたソースからダウンロードを優先します。 失敗すると、mkスクリプトとdefconfigで設定されたミラーソースを試み、最終的に公式のバックアップソースに頼る。 公式ツリーでは、ほとんどのソースコードはウィジェットを使用して取得されます。小部分のみがそれぞれのgit、mercurial、またはsvnリポジトリを介して行われます。

## 2. . 環境変数の設定 {#2-setting-environment-variables}

SDK ディレクトリー:

```text
source buildroot/envsetup.sh <config_name>
```

config_nameは、コンパイル用の特定のプラットフォームを選択するために、ソースコードbuildroot/envsetup.shでリストすることができます。

## 3. . コンパイルモジュールとシステム {#3-compilation-modules-and-systems}

適切なコンパイルプラットフォームを選択し、各パッケージをコンパイルして、主に3つの部分で構成されます。設定、ビルド、インストール。 手順は以下の通りです。 ビルドルートディレクトリを入力してください: &lt;package&gt; を実行してパッケージとその依存関係を構築およびインストールします。 Buildrootに依存するパッケージには、独立して呼び出すことができる多くの特別な設定のターゲットがあります。 こんな感じ:

```text
make <package>-<target>
```

| コマンド/ターゲット | 説明 |
| --- | --- |
| ソース | ソースコード(ダウンロードのtarball、クローンソースリポジトリなど)を取得する |
| は、 | ソフトウェアパッケージの構築に必要なすべての依存関係の構築とインストール |
| エキストラ | パッケージビルドディレクトリにソースコードを配置します(tarball を抽出し、ソースコードをコピーするなど) |
| パッチ | パッチを適用します。 |
| 設定 | 設定コマンドを実行すると、任意のコマンドが |
| ビルド | コンパイルコマンドを実行する |
| インストールステージング | ターゲットパッケージ: ステージングディレクトリにパッケージの必要なインストールを実行します |
| インストール | ターゲットパッケージ: 以前の2つのインストールコマンドを実行します。ホストパッケージ: ホストディレクトリにパッケージのインストールを実行します |

他にも便利なターゲットがあります

| コマンド/ターゲット | 説明 |
| --- | --- |
| ショー依存症 | ソフトウェアパッケージを作成するために必要な依存関係を表示 |
| クリーン | パッケージのクリーンコマンドを実行し、ターゲットとステージングディレクトリからソフトウェアをアンインストールすることもできます。 これはすべてのパッケージでは実装されていないことに注意してください |
| ジルクリーン | パッケージビルドディレクトリ全体を削除します。 |
| 再構築 | コンパイルコマンドを再実行する |
| 再構成 | 設定コマンドを再実行する |

例えば、ロックチップテストパッケージの修正をビルド、設定、インストール、再構築する:

```text
### Compile package
buildroot$ make rockchip-test-configure
buildroot$ make rockchip-test-build
buildroot$ make rockchip-test-install

### Rebuild package
buildroot$ make rockchip-test-reconfigure
buildroot$ make rockchip-test-rebuild
buildroot$ make rockchip-test-reinstall

### Clean package
buildroot$ make rockchip-test-dirclean
```

設定を変更する必要がある場合は、たとえば、make メニュー設定を実行できます。

```text
buildroot$ make menuconfig
```

設定ツールでは、各メニューエントリの目的を説明する関連するヘルプを見つけることができます。 ツールが設定を完了したら、設定の説明を含む .config ファイルを作成します。 必要なタスクを実行するには、Makefile が使用します。 コマンドの make を実行します。 Buildrootシステムを作成するには、make を実行します。

```text
buildroot$ make
```

保存先 rootfs 設定ファイル `buildroot$ make update-defconfig` Buildroot コンパイルの出力は、いくつかのサブディレクトリを含む出力ディレクトリにあります。

- 画像: 全ての画像の保存ディレクトリ(ext2/4、スカッシュ、cpio、その他の形式の画像など)。
- build: すべてのコンポーネントがコンパイルされます(これは、ホストビルドルートと対象のパッケージで実行するために必要なツールを含みます)。 build/ ディレクトリには、各コンポーネントのサブディレクトリが格納されます。
- ステージング:階層は、ルートファイルシステムの階層に似ています。 このディレクトリには、クロスコンパイルツールチェーンとターゲットに選択したすべてのユーザースペースパッケージのインストールパッケージが含まれています。 しかし、このディレクトリは、ターゲットのルートファイルシステムになるものではありません。多くの開発ファイル、未インストールバイナリ、および埋め込まれたシステムにとって非常に大きなライブラリが含まれているからです。 これらの開発ファイルは、対象の依存関係に必要なコンパイルライブラリやその他のライブラリを提供するために使用されます。
- ターゲット: ほぼ完全なルートファイルシステムが含まれている
- 対象: 必要なすべてが存在する(Buildrootはrootとして実行せず、rootとして実行したくないため、ビルドルートは作成できません)。 また、正しい許可(例えば、忙しいボックスバイナリの setuid)はありません。 そのため、このディレクトリはターゲットに使用しないでください。 代わりに、image/ディレクトリに組み込まれた画像の1つを使用する必要があります。 NFS でroot ファイルシステムに外部イメージをマウントする必要がある場合は、root ユーザとしてイメージ/ディレクトリにイメージを生成する必要があります。 ステージング/と比較して、対象/は選択したターゲットアプリケーションを実行するために必要なファイルとライブラリのみを含みます:開発ファイル(ヘッダーファイル)は存在しません。バイナリは除去されます。
- host: ホストのためにコンパイルされたツールのインストールが含まれています。これは、クロスコンパイルツールチェーンを含むBuildrootの適切な実行に必要なものです。

## 4. . クロスコンパイルツールチェーン {#4-cross-compilation-toolchain}

Buildrootは、クロスコンパイルツールチェーンの構築のためのさまざまなソリューションを提供しています。内部ツールチェーンバックエンドは、設定インターフェイスのBuildrootツールチェーンと呼ばれます。

外部ツールチェーンバックエンドは、設定インターフェイスの外部ツールチェーンとして参照されます。

```text
$ make menuconfig
  -> Toolchain
  │       -> Toolchain type (<choice> [=y])
```

内部ツールチェーンを使用するSDKのデフォルト。

### 4.1 内部ツールチェーンバックエンド {#41-internal-toolchain-backend}

内部ツールチェーンバックエンドは、ターゲット埋め込まれたシステムでユーザースペースアプリケーションやライブラリに使用されている建物の前にクロスコンパイルツールチェーンを構築する組み込みバックエンドです。 このバックエンドは、ビルドルートの歴史的なバックエンドであり、uClibc Cライブラリの使用に限定されています(つまり、このバックエンドでは、 glibc と eglibc C ライブラリはサポートされていません。 glibc または eglibc を使用したソリューションについては、外部ツールチェーンのバックエンドとクロス・イステム・ツールチェーン・バックエンドを参照してください。 利点: Buildroot Fastとの良好な互換性, 必要な欠点をビルドするだけ: クリーンプロセス中にツールチェーンを再構築する必要があります, 時間がかかる. ビルド時間を短縮したい場合は、外部ツールチェーンバックエンドを使用するようにしてください。 uClibc Cライブラリに限定。

### 4.2 外部ツールチェーンバックエンド {#42-external-toolchain-backend}

外部ツールチェーンバックエンドは、既存の事前ビルドされたクロスコンパイルツールチェーンの使用を可能にします。 Buildrootは、一般的なクロスコンパイルツールチェーン(ARMのLinaro、ARMのソースコードベンチ、x86、x86-64、PowerPC、MIPS、SuperH、ADIのBlackfinツールチェーン、Microblazeツールチェーン用のXilinxなど)を認識し、それらを自動的にダウンロードしたり、ローカルにダウンロードしたりインストールしたりできるカスタムツールチェーンにポイントすることができます。 利点: よく知られている、よくテストされた交差コンパイルツールチェーンの使用を許可します。 組み込みLinuxシステムの全体的なビルド時間に通常非常に重要であるクロスコンパイルツールチェーンのビルド時間を控えます。 uClibc: glibc と eglibc ツールチェーンがサポートされていない。 欠点: あらかじめ構築された外部ツールチェーンが欠陥がある場合、クロスツールチェーンで外部ツールチェーンを構築しない限り、ツールチェーンベンダーからソリューションを取得することは困難です。 SDK ディレクトリには、組み込みのクロスコンパイルが付属しています。 Buildrootの外部ツールチェーンがSDKプリビルトディレクトリにあらかじめビルドされたクロスコンパイルを使用する際、次のようになります。

| ディレクトリ | 説明 |
| --- | --- |
| プレビルド/gcc/linux-x86/aarch64/gcc-arm-10.3-2021.07-x86_64-aarch64-none-linux-gnu | gccアーム 10.3.1 64ビットツールチェーン |
| プレビルド/gcc/linux-x86/arm/gcc-arm-10.3-2021.07-x86_64-arm-none-linux-gnueabihf | gccアーム 10.3.1 32ビットツールチェーン |

ツールチェーンは、以下のバイドクラウドディスクからダウンロードできます。ツールチェーンダウンロードSDKが単一のモジュールまたはサードパーティアプリケーションを構築する必要がある場合は、クロスコンパイル環境を設定する必要があります。 例えば、RK3562 のクロスコンパイルツールはビルドルート/出力/rockchip_rk3562/host/usr ディレクトリにあります。 ツールのbin/ディレクトリと、aarch64-buildroot-linux-gnu/bin/ディレクトリは環境変数として設定する必要があります。 スクリプトを実行して、トップレベルのディレクトリにある環境変数を自動的に構成します。

```text
source buildroot/envsetup.sh rockchip_rk3562
```

コマンドを入力してビューへ:

```text
cd buildroot/output/rockchip_rk3562/host/usr/bin
./aarch64-linux-gcc --version
```

このページでは、以下の情報を印刷します。

```text
aarch64-linux-gcc.br_real (Buildroot) 12.3.0
```

外部ツールチェーンがSDKで構築されたツールチェーンを必要とする場合、configs/rockchip/toolchain/*の関連構成は統合できます。

## 5. .. ccache Buildroot の使用 {#5-using-ccache-buildroot}

デフォルトでは、BuildrootのSDKコンパイルはccacheを有効にしており、コンパイラキャッシュです。 キャッシュは $HOME/.buildroot-ccache にあります。 キャッシュを削除したい場合は、このディレクトリを外すだけです。 また、実行中のmake ccache-stats でキャッシュ(サイズ、ヒット数、ミスなど)に関する統計情報を得ることができます。

## 6. .. パッケージのダウンロードの場所 {#6-package-download-location}

Buildrootでダウンロードした様々なtarballは、デフォルトでdlディレクトリであるBR2_DL_DIRにあります。 dlパッケージのプリセットは、コンパイル効率を改善し、サードパーティのパッケージのダウンロード障害のある問題を解決できます。 BUILDROOT_DL_DIR環境変数を設定することでSDKダウンロード場所を指定できます。

```text
$ export BUILDROOT_DL_DIR <shared download location>
```

環境変数を設定するために~/.bashrc に行を追加します。

ダウンロード場所は、BR2_DL_DIRオプションで.configファイルでも設定できます。 この値は、BUILDROOT_DL_DIR環境変数で上書きされます。

## 7. . Buildrootで新しいソフトウェアパッケージを追加する方法 {#7-how-to-add-new-software-packages-in-buildroot}

新規ソフトウェアパッケージ(ユーザースペースライブラリやアプリケーション)をBuildrootに統合する方法 ビルドルート/パッケージ/ロックチップ/* の関連パッケージを参考にして、新しいパッケージを追加してください。

### 7.1 パッケージディレクトリでソフトウェアのディレクトリを作成する {#71-create-a-directory-for-your-software-in-the-package-directory}

例えば、package/rockchip の

### 7.2 Config.in ファイル {#72-configin-file}

次に、Config.inファイルを作成します。これは、設定ツールで使用して表示されているロックチップソフトウェアに関連するオプションの説明を含みます。 基本的には以下を含む必要があります。

```text
menuconfig BR2_PACKAGE_ROCKCHIP
        bool "Rockchip Platform"

if BR2_PACKAGE_ROCKCHIP

config BR2_PACKAGE_ROCKCHIP_HAS_ISP1
        bool
        help
         Has Rockchip ISP1
```

### 7.3 .mkファイル {#73-mk-files}

一番難しい部分です。 rockchip.mk という名前のファイルを作成します。 ダウンロード、設定、ビルド、インストールなどについて説明しています。 パッケージの種類によっては、.mk ファイルが異なる方法で記述されなければなりません。一般的なソフトウェアパッケージの Makefile(自動化ツールや CMake を使用していません): これらは、自動化されたツールに基づいてパッケージに使用されるインフラに基づいていますが、開発者からより多くの作業が必要です。 それらはパッケージの構成、コンパイル、インストール、およびクリーニングが行われるべきであることを指定します。 このインフラは、使用しなければなりません

ビルドシステムとして自動化されたツールを使用しない全てのパッケージ 将来的には、他の専門インフラシステムが他のビルドのために書かれているかもしれません。 自動ツール(autoconf、automakeなど)に基づくソフトウェアの Makefile: 自動ツールは、非常に一般的なビルドシステムであるため、これらのパッケージに専用のインフラストラクチャーを提供します。 このインフラは、ビルドシステム自動化ツールを使用して、それらに依存する新しいソフトウェアパッケージに使用する必要があります。 CMakeをベースにソフトウェアのMakefile:CMakeは、標準化された動作を持つより一般的なビルドシステムであるため、これらのパッケージに専用のインフラストラクチャを提供します。 CMakeに依存する新しいソフトウェアパッケージにこのインフラを使用する必要があります。

## 8. . パッケージ名、構成項目の名前と Makefile 変数の関連性 {#8-relationships-between-package-name-configuration-items-name-and-makefile-variable}

Buildrootでは、パッケージディレクトリ名(および*.mkファイルの名前)であるパッケージ名(パッケージ名)という関係があります。設定項目の名前はConfig.inファイルで宣言されます。 Makefile変数接頭辞。 以下は、パッケージディレクトリと*mkの名前がパッケージ名そのもの(例:package/foo- bar_boo/foo-bar_boo.mk)の一貫性を維持するために使用しなければなりません。 対象名はパッケージ名自体(例、foo-barboo); です。 構成項目は、'-' 文字を置換し、BR2_PACKAGE (例: BR2_PACKAGE_FOO_BAR_BOO)に接頭するパッケージ名です。 .mk 変数のサフィックスは、'-' 文字を '_'(例、FOO_BAR_BOO_VERSION) に置換する、プレフィックスとして、 キャピタルパッケージ名から始まります。

## 9. . GitHubからソフトウェアパッケージを追加する方法 {#9-how-to-add-a-software-package-from-github}

GitHubで管理されているソフトウェアパッケージは、リリースされたパッケージのダウンロードリンクが一般的ではありません。 ただし、GitHubリポジトリからソフトウェアパッケージを直接ダウンロードすることが可能です。

```text
FOO_VERSION = v1.0 # tag or (abbreviated) commit ID
FOO_SITE = http://github.com/<user>/<package>/tarball/$(FOO_VERSION)
```

注記

• FOO_VERSIONは、タグまたはコミットIDのいずれかのどちらかになります。

• GitHub で生成された tarball 名は、Buildroot のデフォルト値(foo-1234567.tar.gz)にマッチします。そのため、.mk ファイルでは指定する必要はありません。

• コミット ID をバージョンとして使用する場合、一般的には SHA1 の 7 文字が十分です。

## 日 時 カスタムモジュール開発 {#10-custom-module-development}

各モジュールのカスタム開発のための&lt;SDK&gt;/buildroot/configs/rockchip*の構成スイッチを参照してください。

```text
buildroot$ tree -L 2 configs/rockchip/
configs/rockchip/
├── base  # General base packages
│   ├── base.config
│   ├── common.config
│   ├── kernel.config
│   ├── recovery.config
│   └── tiny.config
├── benchmark.config # Benchmark scoring test tools
├── chips # Chip-related configurations
│   ├── rk3036_arm.config
│   ├── rk3036.config
│   ├── rk312x_arm.config
│   ├── rk312x.config
│   ├── rk3288_arm.config
│   ├── rk3288.config
│   ├── rk3308_aarch64.config
│   ├── rk3308_arm.config
│   ├── rk3308.config
│   ├── rk3326_aarch64.config
│   ├── rk3326_arm.config
│   ├── rk3326.config
│   ├── rk3399_aarch64.config
│   ├── rk3399_arm.config
│   ├── rk3399.config
│   ├── rk3399pro_aarch64.config
│   ├── rk3399pro_arm.config
│   ├── rk3399pro.config
│   ├── rk3399pro_npu_aarch64.config
│   ├── rk3399pro_npu_arm.config
│   ├── rk3399pro_npu.config
│   ├── rk3528_aarch64.config
│   ├── rk3528.config
│   ├── rk3562_aarch64.config
│   ├── rk3562_arm.config
│   ├── rk3562.config
│   ├── rk3566_rk3568_aarch64.config
│   ├── rk3566_rk3568_arm.config
│   ├── rk3566_rk3568.config
│   ├── rk3588_aarch64.config
│   ├── rk3588_arm.config
│   └── rk3588.config
├── chromium.config # Chromium browser
├── debug.config # Debug tool configuration
├── electric.config # Electric power configuration
├── font # Font configuration
│   ├── chinese.config
│   └── font.config
├── fs # File system format configuration
│   ├── e2fs.config
│   ├── exfat.config
│   ├── ntfs.config
│   ├── ubifs.config
│   └── vfat.config
├── gdb.config # GDB debugging
├── gpu # GPU configuration
│   └── gpu.config
├── libcamera.config # libcamera configuration
├── locale
│   ├── chinese.config
│   └── locale.config
├── multimedia # Multimedia configuration
│   ├── audio.config
│   ├── camera.config
│   ├── gst
│   ├── mpp.config
│   └── rockit.config
├── npu2.config # NPU configuration
├── powermanager.config # Power management configuration
├── rknn_demo.conf
├── tee_aarch64_v2.config
├── test.config
├── toolchain # Toolchain configuration
│   ├── arm_10_aarch64.config
│   ├── arm_10_armhf.config
│   └── arm_8_armhf.config
├── weston.config # Weston configuration
├── wifibt # RKWIFIBT network configuration
│   ├── bt.config
│   ├── network.config
│   └── wireless.config
└── x11.config # X11 configuration
...
```

## 11.11.11 デスクトップアプリケーション {#11-desktop-applications}

Buildroot は、Wayland プロトコルに基づいて、デフォルトで表示バックエンドとして Weston DRM を使用します。 下記の図に示すように:

![英文の技術的な図](/docs/rockchip-buildroot/assets/en-p013-figure-01.webp)

これらのWestonアプリケーションは、Chromiumブラウザ、ターミナル、ランチャー設定、カメラプレビュー、マルチチャンネルビデオ、GPU、マウス、およびその他のデモなどのステータスバー、背景の基本的な構成オプションを提供しています。 デモをもっと見ると、 /etc/xdg/weston/weston.ini.d/* の設定で追加できます。 ウェストンパラメータの設定と使用方法の詳細については、ウェストン開発を参照してください。 注:第三者のUIフレームワークは、商用許可なしに侵害の危険性を伴う可能性があります。 ビルドルートQT/Enlightenment/Minigui/LVGL、またはRockchipプラットフォーム上のその他のUIフレームワークを使用する場合、サードパーティの認可とテクニカルサポートが必要です。Rockchipは関連する技術サポートやメンテナンスを正式に提供していません。

### 11.1 ウェストンアプリケーション {#111-weston-applications}

ウェイランドで利用するウェストンクライアントに関連するアプリケーション:

```text
/usr/bin/#
├── weston-calibrator
├── weston-clickdot
├── weston-cliptest
├── weston-confine
├── weston-content_protection
├── weston-debug
├── weston-dnd
├── weston-editor
├── weston-eventdemo
├── weston-flower
├── weston-fullscreen
├── weston-image
├── weston-multi-resource
├── weston-presentation-shm
├── weston-resizor
├── weston-scaler
├── weston-screenshooter
├── weston-simple-damage
├── weston-simple-dmabuf-egl
├── weston-simple-dmabuf-v4l
├── weston-simple-egl
├── weston-simple-shm
├── weston-simple-touch
├── weston-smoke
├── weston-stacking
├── weston-subsurfaces
├── weston-tablet
├── weston-terminal
├── weston-touch-calibrator
├── weston-transformed
```

### 11.2 啓発デスクトップアプリケーション {#112-enlightenment-desktop-application}

関連する設定を以下のように有効化します。

```text
BR2_PACKAGE_EFL=y
BR2_PACKAGE_LUAJIT=y
BR2_PACKAGE_EFL_GSTREAMER1=y
BR2_PACKAGE_ENLIGHTENMENT=y
BR2_PACKAGE_EFL_WAYLAND=y
```

実際の実行インターフェースは、次のイメージで表示されます。

![英文の技術的な図](/docs/rockchip-buildroot/assets/en-p014-figure-01.webp)

### 11.3 LVGLデスクトップアプリケーション {#113-lvgl-desktop-application}

関連する設定は、次のようになります。

```text
BR2_PACKAGE_LVGL=y
BR2_PACKAGE_LVGL_COLOR_DEPTH=32
BR2_PACKAGE_LV_DRIVERS=y
BR2_PACKAGE_LV_DRIVERS_USE_DRM=y
BR2_PACKAGE_LVGL_DEMO=y
BR2_PACKAGE_RK_DEMO=y
BR2_PACKAGE_LVGL_DEMO_USE_DRM=y
BR2_PACKAGE_FREETYPE=y
```

![英文の技術的な図](/docs/rockchip-buildroot/assets/en-p015-figure-01.webp)

## 日 時 ユーザーとパスワード {#12-user-and-password}

ユーザ: root パスワード: ロックチップ

## 日 時 ウェストン・デベロッパー {#13-weston-development}

WestonはWaylandのオープンソース表示プロトコルの公式なリファレンス実装で、Westonのdrumバックエンドを使用するRockchip Buildroot SDKのデフォルト表示サービスです。

### 13.1 構成方法 {#131-configuration-ways}

ビルドルートSDKでウェストンを構成する方法はいくつかあります。 ブートパラメータ これらは、Weston --tty=2 などの西尾を始めるときにコマンドによって実行されるパラメーターです。 は /etc/init.d/S49weston にあり、SDK コードの対応する場所は: buildroot/package/weston/S49weston です。 b. weston.iniの構成ファイル

/etc/xdg/weston/weston.ini と /etc/xdg/weston/weston.ini.d/ にある .ini ファイル。 SDK コードの対応する場所は、例えばbuildroot/board/rockchip/common/base/etc/xdg/weston/weston.iniです。 参照:https://fossies.org/linux/weston/man/weston.ini.man c。 特別な環境変数 これらのタイプの環境変数は、一般的に /etc/profile.d/weston.sh に設定され、SDK コードの対応する場所は: buildroot/package/weston/weston.sh . d. 動的設定ファイル DRMバックエンド表示機能では、Buildroot SDK の Weston は、動的設定サポートを提供しています。 デフォルトパスは /tmp/.weston_drm.conf で、環境変数 WESTON_DRM_CONFIG で指定できます。 Udev ルール udev ルールで、Weston の入力デバイスの構成の一部が実行される必要があります。

## 日 時 特定の構成 {#14-specific-configuration}

### 14.1 スクリーンの同一証明 {#141-screen-identification}

出力(ヘッド)名を使用して、画面デバイスを区別します。 ウェストンブートログから特定の情報を取得できます。

```text
# weston&
[02:11:29.746] DRM: head 'DSI-1' found ...
```

### 14.2 マウススタイルとサイズ {#142-mouse-style-and-size}

Westonは、weston.ini設定ファイルのシェルセクションでマウススタイルとサイズを設定しています。

```text
# /etc/xdg/weston/weston.ini

[shell]
cursor-theme=whiteglass # Buildroot SDK supports comix/obsidian/xcursor/xcursor-transparent mouse theme packages
cursor-size=24
```

### 14.3 ステータスバーの構成 {#143-status-bar-configuration}

Westonは、weston.ini設定ファイルのシェルセクションでステータスバーの背景色、位置、スケーリングを設定し、ランチャーセクションでクイックスタートプログラムを設定するようサポートしています。

```text
# /etc/xdg/weston/weston.ini

[shell]
panel-color=0x90ff0000
# Color format is ARGB8888

panel-position=bottom
# top|bottom|left|right|none, none means disabled

panel-scale=4
# 4x scaling

[launcher]
icon=/usr/share/icons/gnome/24x24/apps/utilities-terminal.png
# Icon path

path=/usr/bin/gnome-terminal
# Shortcut launch command
```

### 14.4 背景構成 {#144-background-configuration}

Westonは、weston.ini設定ファイルのシェルセクションで背景パターンと色を設定し、デスクトップランチャーセクションでクイックスタートプログラムの設定をサポートしています。

```text
# /etc/xdg/weston/weston.ini

[shell]
background-image=/usr/share/backgrounds/gnome/Aqua.jpg
# Absolute path of the background pattern (wallpaper)

background-type=tile
# scale|scale-crop|tile

background-color=0xff002244
# Color format is ARGB8888, takes effect when no background pattern is set

[desktop-launcher]
icon=/usr/share/icons/hicolor/256x256/apps/chromium.png
# Icon path

path=/usr/bin/chromium www.baidu.com
# Shortcut launch command
displayname=chromium
# Display name
```

### 14.5 スタンバイおよびロック スクリーン構成 {#145-standby-and-lock-screen-configuration}

Westonのアイドルスタンバイ期間は、起動パラメータまたはweston.iniファイルのコアセクションで次のように設定できます。

```text
# /etc/init.d/S49weston
start_weston()
{
  /usr/bin/weston --idle-time=0&  # 0 means no standby, unit is seconds
}
```

または:

```text
# /etc/xdg/weston/weston.ini

[core]
idle-time=10
```

Westonのロック画面は、weston.iniファイルのシェルセクションで以下のように設定できます。

```text
# /etc/xdg/weston/weston.ini

[shell]
locking=false
# Disable lock screen

lockscreen-icon=/usr/share/icons/gnome/256x256/actions/lock.png
# Unlock button image

lockscreen=/usr/share/backgrounds/gnome/Garden.jpg
# Lock screen background
```

### 14.6 表示色フォーマットの構成 {#146-display-color-format-configuration}

Buildroot SDK の Weston のデフォルト表示形式は ARGB8888 です。 いくつかの低パフォーマンスプラットフォームでは、weston.iniのコアセクションでRGB565として設定できます。

```text
# /etc/xdg/weston/weston.ini

[core]
gbm-format=rgb565
# xrgb8888|argb8888|rgb565|xrgb2101010
```

各画面の表示形式は、以下の通り、weston.iniの出力セクションで個別に設定できます。

```text
# /etc/xdg/weston/weston.ini

[output]
name=LVDS-1

gbm-format=rgb565
# xrgb8888|argb8888|rgb565|xrgb2101010
```

### 14.7 スクリーンのオリエンテーションの構成 {#147-screen-orientation-configuration}

ウェストン画面表示の方向は、以下の通り、weston.iniの出力セクションで設定できます。

```text
# /etc/xdg/weston/weston.ini

[output]
name=LVDS-1

transform=rotate-90
# normal|rotate-90|rotate-180|rotate-270|flipped|flipped-90|flipped-180|flipped-270
```

動的画面のオリエンテーション設定が必要な場合は、以下のように動的設定ファイルで設定できます。

```text
echo "output:all:rotate90" > /tmp/.weston_drm.conf # Rotate all screens by 90 degrees
echo "output:eDP-1::rotate180" > /tmp/.weston_drm.conf # Rotate eDP-1 by 180 degrees
```

### 14.8 決断およびスケール構成 {#148-resolution-and-scaling-configuration}

画面解像度と西尾のスケーリングは、以下の通り、weston.iniファイルの出力セクションで設定できます。

```text
# /etc/xdg/weston/weston.ini

[output]
name=LVDS-1

mode=1280x800
# Must be a valid resolution supported by the screen

scale=2
# Must be an integer multiple, support applications to achieve scaling
```

特定の解像度(物理分解能が変更されていないまま)にスケールする必要がある場合は、次のようにWESTON_DRM_VIRTUAL_SIZE環境変数を介してすべての画面のサイズを設定できます。

```text
# /etc/profile.d/weston.sh
export WESTON_DRM_VIRTUAL_SIZE=1024x768
```

解像度とスケーリングを動的に設定する必要がある場合は、次のように動的設定ファイルを使用します。

```text
echo "output:HDMI-A-1:mode=800x600" > /tmp/.weston_drm.conf # Change the resolution of HDMI-A-1 to 800x600
echo "output:eDP-1:rect=<10,20,410,620>" > /tmp/.weston_drm.conf # Display eDP-1 at position (10,20), scaled to a size of 400x600
echo "output:HDMI-A-1:size=1920x1080" > /tmp/.weston_drm.conf # Scale HDMI-A-1 to 1080p, with the physical resolution unchanged
```

スケールが取れるときは、ハードウェア VOP ディスプレイ モジュールがスケーリングをサポートしていない場合は、処理のために RGA に依存する必要があります。

### 14.9 凍結画面 {#149-freeze-screen}

ウェストンの起動時に、画面が黒くなるUI表示にブートロゴから移行する簡単な方法があります。 画面が黒くなるのを防ぐ必要がある場合は、次のメソッドで、Weston画面のコンテンツを簡単にフリーズできます。UIが起動した後に表示を開始するには、カスタム --warm-up パラメータを使用します。

```text
# /etc/init.d/S49weston
start_weston()
{
  /usr/bin/weston --warm-up&
}
```

または

```text
# /etc/init.d/S49weston
start_weston()
{
  export WESTON_FREEZE_DISPLAY=/tmp/.weston_freeze # Set special configuration file path
  touch /tmp/.weston_freeze # Freeze display
  /usr/bin/weston&
  sleep 1 && rm /tmp/.weston_freeze& # Unfreeze after 1 second
}
```

または

```text
# /etc/init.d/S49weston
start_weston()
{
  echo "output:all:freeze" > /tmp/.weston_drm.conf # Freeze display
  /usr/bin/weston&
  ...
  sleep 1 && echo "output:all:unfreeze" > /tmp/.weston_drm.conf& # Unfreeze after 1 second
}
```

### 14.10 スクリーンの状態の構成 {#1410-screen-status-configuration}

DRMフレームワークは、画面の状態設定の強制をサポートしています。

```text
echo on > /sys/class/drm/card0-HDMI-A-1/status # Force HDMI-A-1 to be in the connected state
# on|off|detect, detect for hot-plug
```

より特定の動的画面の状態設定では、以下のような動的設定ファイルを使うことができます。

```text
echo "output:DSI-1:off" > /tmp/.weston_drm.conf # Turn off DSI (without unplugging)
echo "output:HDMI-A-1:freeze" > /tmp/.weston_drm.conf # Freeze HDMI-A-1
echo "output:eDP-1:on" > /tmp/.weston_drm.conf # Turn on eDP
echo "compositor:state:off" > /tmp/.weston_drm.conf # Suspend display
echo "compositor:state:sleep" > /tmp/.weston_drm.conf # Suspend display, wake up with touch screen
echo "compositor:state:freeze" > /tmp/.weston_drm.conf # Freeze display
echo "compositor:state:on" > /tmp/.weston_drm.conf # Wake up display
```

### 14.11 マルチスクリーン管理 {#1411-multi-screen-management}

Buildroot SDKのWestonは、マルチスクリーンミラーリングディスプレイ、マルチスクリーン拡張表示、画面位置設定、ホットプラグ機能をサポートしています。 ミラー表示では、ハードウェアVOPディスプレイモジュールがスケーリングをサポートしていない場合は、処理用にRGAを使用するようにします。 関連構成は、以下のような環境変数で設定されます。

```text
# /etc/profile.d/weston.sh
export WESTON_DRM_PRIMARY=HDMI-A-1 # Specify HDMI-A-1 as primary monitor
export WESTON_DRM_SINGLE_HEAD=1 # Force using single monitor
export WESTON_DRM_MIRROR=1 # In mirror mode (multi-screen with the same display), without setting this environment variable will be with different display
export WESTON_DRM_KEEP_RATIO=1 # In mirror mode, scaling maintains the aspect ratio, without setting this variable will be full screen by force
export WESTON_DRM_HEAD_MODE=primary # Only enable primary monitor
export WESTON_DRM_HEAD_MODE=internal # Only enable internal monitors
export WESTON_DRM_HEAD_MODE=external # Only enable external monitors
export WESTON_DRM_HEAD_MODE=external-dual # Enable all monitors, and prefer the external ones
export WESTON_DRM_HEAD_FALLBACK=1 # Fallback to any available monitor when none matched
export WESTON_DRM_MASTER=1 # Allow disabling unused monitors

export WESTON_OUTPUT_FLOW=horizontal # Laying outputs horizontally by default
export WESTON_OUTPUT_FLOW=vertical # Laying outputs vertically by default
export WESTON_OUTPUT_FLOW=same-as # Laying outputs at (0,0) by default
```

また、weston.iniの出力セクションで個別に特定の画面を無効化するサポートも行っています。

```text
# /etc/xdg/weston/weston.ini

[output]
name=LVDS-1

mode=off
# off|current|preferred|<WIDTHxHEIGHT@RATE>
```

動的設定ファイルも、以下のような機能で使用できます。

```text
echo "output:HDMI-A-1:pos=100,200" > /tmp/.weston_drm.conf # Set HDMI display position
echo "output:HDMI-A-1:prefer" > /tmp/.weston_drm.conf # Set applications to default display on HDMI
echo "output:HDMI-A-1:primary" > /tmp/.weston_drm.conf # Set HDMI as the primary display
```

### 14.12 入力デバイスの設定 {#1412-configuration-of-input-devices}

Westonサービスはデフォルトで少なくとも1つの入力デバイスが必要です。 入力デバイスがない場合、weston.iniのコアセクションの特別な設定が必要です。

```text
# /etc/xdg/weston/weston.ini

[core]
require-input=false
```

Westonに複数の画面がある場合、udevルールのWL_OUTPUT envを経由して、入力デバイスを画面に結合することができます。

```text
# /lib/udev/rules.d/99-goodix-ts.rules
ATTRS{name}=="goodix-ts", ENV{WL_OUTPUT}="HDMI-A-1"
```

WL_SEAT を構成するか、または:

```text
# /lib/udev/rules.d/99-goodix-ts.rules
ATTRS{name}=="goodix-ts", ENV{WL_SEAT}="seat1"
```

```text
# /etc/xdg/weston/weston.ini

[output]
name=LVDS-1

seat=seat1
```

または、次のような動的設定ファイルを介して:

```text
echo "output:HDMI-A-1:input=*" > /tmp/.weston_drm.conf # Match all devices
echo "output:HDMI-A-1:input=" > /tmp/.weston_drm.conf # Disable input
echo "output:HDMI-A-1:input=event6" > /tmp/.weston_drm.conf
echo "output:HDMI-A-1:input=goodix*" > /tmp/.weston_drm.conf
echo "output:HDMI-A-1:input=goodix-ts" > /tmp/.weston_drm.conf
```

入力デバイスのベンダーID、製品ID、デバイス名は、以下のようなevtestツールで取得できます。

```text
# evtest /dev/input/event8 | head -3
Input driver version is 1.0.1
Input device ID: bus 0x18 vendor 0xdead product 0xbeef version 0x28bb
Input device name: "goodix-ts"
```

### 14.13 タッチスクリーンの口径測定 {#1413-touchscreen-calibration}

Westonがタッチスクリーンの口径測定を必要とする場合、次の通り、WESTON_TOUCH_CALIBRATION環境変数で実行できます。

```text
# /etc/profile.d/weston.sh
export WESTON_TOUCH_CALIBRATION="1.013788 0.0 -0.061495 0.0 1.332709 -0.276154"
```

あるいは、以下のようにudevルールで設定できます。

```text
# /lib/udev/rules.d/99-goodix-ts.rules
ATTRS{name}=="goodix-ts", ENV{LIBINPUT_CALIBRATION_MATRIX}="1.013788 0.0 -0.061495 0.0 1.332709 -0.276154"
```

校正パラメータは、ウェストンキャリブレーションツールを使用して取得できます。Weston-calibrator。 ツールを実行した後、ランダムなポイント数を生成します。 順序でクリックしたら、口径測定パラメータは次のように出力されます。 最終的な口径測定値:1.013788 0.0 -0.061495 0.0

1.332709 -0.276154 または、Weston が提供する別の口径測定ツールが使用できます。Weston-touch-calibrator. 以下のように設定が必要です。

```text
# /etc/xdg/weston/weston.ini

[libinput]
touchscreen_calibrator=true
calibration_helper=/bin/weston-calibration-helper.sh
```

### 14.14 GPUなしでプラットフォーム上での構成 {#1414-configuration-on-the-platform-without-gpu}

SDK の Weston は、デフォルトでレンダリングアクセラレーションに GPU を使用します。 GPUやGPUのないプラットフォームでは、十分な強力ではありません。代わりにRockchipRGA 2Dアクセラレーションも使用できます。 詳細な設定では、ビルドルートSDKでBR2_PACKAGE_LINUX_RGAとBR2_PACKAGE_WESTON_DEFAULT_PIXMANを有効にする必要があります。

### 14.15 ARM AFBC の修飾子構成 {#1415-arm-afbc-modifier-configuration}

チップがAFBCをサポートした際、SDKのウェストンは、ディスプレイ用のGPUベースのAFBC圧縮フォーマットの使用をサポートしています。 特定の構成:

```text
# /etc/profile.d/weston.sh
# export WESTON_DISABLE_ATOMIC=1
export WESTON_ALLOW_GBM_MODIFIERS=1
```

### 14.16 UIの決断を減らして下さい {#1416-reduce-ui-resolution}

UI のパフォーマンスや DDR 帯域幅が不足しているときは、UI 解像度を削減できます。 特定の構成:

```text
echo "output:HDMI-A-1:down-scale=0.5" >> /tmp/.weston_drm.conf # UI scaling by 0.5x
```

詳細は、西尾開発のドキュメント&lt;SDK&gt;/docs/cn/Linux/Graphics/Rockchip_Developer_Guide_Buildroot_Weston_CN.pdfを参照することができます。

## 15. . スクリーンショット機能 {#15-screenshot-function}

```text
buildroot:/# killall weston
buildroot:/# weston --debug&
buildroot:/# weston-screenshooter
```

現在の画面をキャプチャします。

## 16.16.(日) 中国ディスプレイのサポート {#16-support-for-chinese-display}

ウェストンの設定は、次の通りです。

```text
$ cat /etc/xdg/weston/weston.ini
[terminal]
font=Source Han Sans CN Medium
font-size=14
term=xterm-256color
```

buildroot の configs/rockchip/locale/ から chinese.config をインポートするか、次の設定を有効にします。

```text
BR2_TOOLCHAIN_GLIBC_GCONV_LIBS_COPY=y
BR2_PACKAGE_BUSYBOX_UNICODE=y
# BR2_ENABLE_LOCALE_PURGE is not set
BR2_GENERATE_LOCALE="zh_CN.UTF-8"
```

buildroot で環境変数の設定:

```text
root@rk3588:/# cat /etc/profile.d/lang.sh
export LANG=zh_CN.utf8
```

以下のように buildroot で関連するコミット:

```text
buildroot$ git log --oneline
c476944fee configs: locale.config: Disable BR2_ENABLE_LOCALE_PURGE
f9654d67c8 localedef: Sync with 2018 SDK
2cbb75a54c coreutils: Support bypassing Unicode when printing
15340338dc busybox: Support bypassing Unicode when printing
5e9b8ba00c configs: rockchip: Add locale.config
863eed048e busybox: Support enabling unicode

device/rockchip$ git log --oneline
5c42211 post-rootfs.sh: Support setting LANG environment
```

## ソースの違いとサプリメント {#source-differences-and-supplements}

中国語§3は、ターゲット/欠乏`/dev/`デバイスファイルと明示的に言う;フレーズを英語の省略。 中国語は、クロスコンパイルツールチェーンを除くすべてのコンポーネントとしてビルド/を記述します。一方、英語はすべてのコンポーネントを言います。 どちらのステートメントも、指定したSDKに適用されると仮定せずに記録されます。 中国語§7はパッケージパス`builroot/package/rockchip/*`を綴ります;英語は`buildroot/package/rockchip/*`を持っています。 英語§8は、その交換文字の賛辞でアンダースコアを省略します。中国語と例では`_`を使用します。 実際のSDKを確認します。

[ツールチェーン/工具链/ツールチェーン/ツールチェーン](https://eyun.baidu.com/s/3smN9fml)

[ArmSoM Docs](https://docs.armsom.org/)

[西本ソース参照](https://fossies.org/linux/weston/man/weston.ini.man)

{% endraw %}
