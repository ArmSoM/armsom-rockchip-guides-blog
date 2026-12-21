---
title: Rockchip Debian開発者ガイド
description: RockchipDebian開発者ガイド — V1.8.0
excerpt: Rockchip Debian開発者ガイド
translation_key: 205-rockchip-debian
slug: 205-rockchip-debian
lang: ja
date: '2026-10-26'
author: ArmSoM 編集部 · Rockchip 資料に基づく
category: system
products: []
tags:
- ArmSoM
- Rockchip
- デビアン
- Linux
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

# Rockchip Debian開発者ガイド

中国語と英語のRockchipDebian V1.8.0ソース(2024-09-20)に基づいて、すべての11技術的なチャプター、コマンド、構成、テーブル、元の図を保持します。 メンテナンス状態、ロードマップ、パフォーマンス図、デフォルトアカウントは、現在のステータスやArmSoMテスト結果ではなく、履歴ソースステートメントです。 実際のボード、SOC、SDK/BSP、カーネル、周辺機器をご使用前にご確認ください。 ソースコマンドやハードウェアテストは実行されません。

英語でPDFは、いくつかのFAQ見出しとコードボックス内の説明を誤って配置し、シェルエスケープや引数を失う。 コード境界と番号 9.1–9.30, サブセクションを含みます, 中国ベースラインに対して復元されます; 英語最終0.19 / 0.20 / 1/2は 9.29/9.30/10/11になります。 ソースは、`-no-sandbox` / `--no-sandbox`、`vvp8enc`をスペルアップし、パディング注文とバージョン値が無事に統一されていない。 デフォルトの資格情報、パスワードレスルート、および無効なサンドボックスは、生産勧告ではなく、元の開発環境を記述します。

| Debianバージョン | プラットフォーム | SoCs はソースで検証 |
| --- | --- | --- |
| 12 | ARM | RK3588, RK3576, RK3568, RK3566, RK3562 |
| 11 | ARM | RK3588, RK3568, RK3566, RK3562, RK3399, RK3288 |
| 10 | ARM | RK3399PRO, PX30, RK3326, RK3288, RK3328, RK3126C |

<!-- source:en p6 unit:0 -->

## 1. . Debianの紹介 {#1-introduction-to-debian}

<!-- source:en p6 unit:1 -->

### 1.1 Debian とは {#11-what-is-debian}

<!-- source:en p6 unit:2 -->

Debianは、さまざまなデバイスで広く使用されている完全無料でオープンソースのLinuxオペレーティングシステムです。 Debianを選ぶ理由は次のとおりです。 DebianはフリーソフトウェアDebianで、フリーかつオープンソースソフトウェアで構成されており、100%無料のままになります。 誰でも無料で利用、変更、配布ができます。 二次開発用のRockchipをベースにDebianシステムを構築できます。 Debian は、安定した安全な Linux ベースのオペレーティングシステムです。 Debianは、ラップトップ、デスクトップ、サーバーなど、さまざまなデバイスで広く使用されているオペレーティングシステムです。 1993年以降、利用者の信頼と安定が十分に受け継がれてきた。 各ソフトウェアパッケージに、合理的なデフォルト設定を提供します。 Debian 開発者は、ライフサイクルを通じて全てのパッケージのセキュリティ更新を継続的に提供できるよう努力しています。 Debian は、ハードウェアサポートを幅広く提供しています。 Linuxカーネルでほとんどのハードウェアがサポートされています。 無償ソフトウェアが十分なサポートを提供していない場合、独自のハードウェアドライバも使用できます。 現在、RockchipRK3588/RK3576/RK356X/RK3399/RK3288などのチップを適応させ、対応しています。 Debianはスムーズなアップデートを提供します。 Debianは、リリースサイクル中に簡単に更新でき、次のメジャーバージョンへの簡単なアップグレードを含む。 Rockchip は Debian Stretch (9) から Debian Buster (10), Bullseye (11), Bookworm (12) に既にアップグレードされています。 Debianは、他の多くの分布のための種子と基盤です。

<!-- source:en p7 unit:3 -->

Ubuntu、Knoppix、PureOS、SteamOS、Tailsなどの多くの一般的なLinuxディストリビューションは、Debianをソフトウェアベースとして選択しました。 Debianは、誰もがDebianアーカイブ内のソフトウェアパッケージを自社のニーズに合ったパッケージで拡張できるように、すべてのツールを提供しています。 Debian プロジェクトはコミュニティです。 Debian は Linux のオペレーティングシステムだけではありません。 世界中から何百ものボランティアが集うソフトウェア。 プログラマやシステム管理者でない場合でも、Debianコミュニティのメンバーになることができます。

<!-- source:en p7 unit:4 -->

### 1.2 Debian 対応バージョン {#12-supported-debian-versions}

<!-- source:en p7 unit:5 -->

| バージョン | サポートされているアーキテクチャ | (予定) 終末期 | 現在の状態 |
| --- | --- | --- | --- |
| Debian 9 "ストレッチ" | アームフとアーム64 | 2022-06 | メンテナンス終了 |
| Debian 10 "バスター" | アームフとアーム64 | 2024-06 | メンテナンス中 |
| Debian 11「ブルズアイ」 | アームフとアーム64 | 2026-06 | メンテナンス中 |
| Debian 12 “ブックワーム” | アームフとアーム64 | 2028-06 | 開発中 |

<!-- source:en p7 unit:6 -->

公式サイトでDebian Long Term Supportバージョンの詳細は、公式サイトから入手できます。

<!-- source:en p7 unit:7 -->

## 2. . Debian でクイックスタート {#2-quick-start-with-debian}

<!-- source:en p7 unit:8 -->

### 2.1 環境設定 {#21-environment-setup}

<!-- source:en p7 unit:9 -->

コンパイルにはUbuntu 22.04システムを使用することをお勧めします。 他の Linux のバージョンでは、ソフトウェアパッケージの対応する調整が必要な場合があります。 システム要件に加えて、他のハードウェアとソフトウェアの要件もあります。 ハードウェア要件: 64ビットシステム、40Gを超えるディスク容量。 複数のプロジェクトをビルドする場合は、ディスク容量が増えます。 ソフトウェア要件: Ubuntu 22.04 システム。 コンパイルSDK環境設定が依存するソフトウェアパッケージのインストールコマンドは以下の通りです。

<!-- source:en p7 unit:10 -->

```text
sudo apt-get update && sudo apt-get install git ssh make gcc libssl-dev liblz4-
tool expect expect-dev g++ patchelf chrpath gawk texinfo chrpath diffstat binfmt-
support qemu-user-static live-build bison flex fakeroot cmake gcc-multilib g++-
multilib unzip device-tree-compiler ncurses-dev libgucharmap-2-90-dev bzip2 expat
gpgv2 cpp-aarch64-linux-gnu libgmp-dev libmpc-dev bc python-is-python3 python2
```

<!-- source:en p8 unit:11 -->

Ubuntu22.04システムや開発用のより高いバージョンを使用することをお勧めします。 コンパイル時にエラーが発生した場合は、エラーメッセージに基づいて対応するソフトウェアパッケージをインストールできます。

<!-- source:en p8 unit:12 -->

### 2.2 ソースコードの取得 {#22-obtaining-the-source-code}

<!-- source:en p8 unit:13 -->

プロジェクトのディレクトリにある、Rockchipのコードサーバが公開したSDKからソースコードを取得。&lt;SDK&gt;/debian 。

<!-- source:en p8 unit:14 -->

### 2.3 編集 {#23-compilation}

<!-- source:en p8 unit:15 -->

Debianのコンパイルに必要なインストールパッケージ

<!-- source:en p8 unit:16 -->

```text
sudo dpkg -i debian/ubuntu-build-service/packages/*
sudo apt-get install -f

Note: The live-build_*.deb is sourced from
https://mirrors.ustc.edu.cn/debian/pool/main/l/live-build/
The debootstrap_*.deb is sourced from
https://mirrors.ustc.edu.cn/debian/pool/main/d/debootstrap/

Alternatively, you can install the dependency environment by:
sudo apt-get remove live-build
git clone https://salsa.debian.org/live-team/live-build.git --depth 1 -b
debian/1%20230131
cd live-build
rm -rf manpages/po/
sudo make install -j8
```

<!-- source:en p8 unit:17 -->

Debian コンパイル SDK プロジェクトにナビゲートし、直接コンパイルします。

<!-- source:en p8 unit:18 -->

```text
./build.sh debian
```

<!-- source:en p8 unit:19 -->

Debian/ ディレクトリーを入力するか:

<!-- source:en p8 unit:20 -->

```text
cd debian/
```

<!-- source:en p8 unit:21 -->

現在のディレクトリ readme.md を参照して下さい。

<!-- source:en p9 unit:22 -->

## 3. . Debianディレクトリ構造 {#3-debian-directory-structure}

<!-- source:en p9 unit:23 -->

```text
debian
├── mk-base-debian.sh ##Retrieve Debian base packages and compile
├── mk-image.sh ##Package to generate ext4 firmware
├── mk-rootfs-<debian-version>.sh ##Adapt for Rockchip hardware acceleration
packages
├── mk-rootfs.sh  ##Point to specific Rootfs version, currently Bullseye and
Bookworm versions are available.
├── overlay ##Common configuration files for Rockchip platform adaptation
├── overlay-debug ##System frequently used debugging tools
├── overlay-firmware ##Storage for some device firmware, such as npu/dp, etc.
├── packages ##Contains precompiled packages for armhf/arm64 system adaptation
with hardware acceleration
├── packages-patches ##Precompiled packages with patches based on official
versions
├── readme.md ##Documentation guide
└── ubuntu-build-service ##Obtain Debian distribution from official sources, can
depend on packages and customize installation of related packages.
```

<!-- source:en p9 unit:24 -->

ディレクトリ構造全体がシェルスクリプトで達成され、ビルド、コンパイル、およびインストールします。このシステムは、Linux Debian ディストリビューション用の Rockchip ハードウェアアクセラレーションパッケージに適応しました。

<!-- source:en p9 unit:25 -->

## 4. . Debian のライブビルド使用ガイド {#4-debian-live-build-usage-guide}

<!-- source:en p9 unit:26 -->

ライブビルドは、ライブシステムイメージの構築のためのスクリプトのスイートです。 ライブビルドの背後にあるアイデアは、設定ディレクトリを使用して、ライブ画像のすべての側面を完全に自動化し、カスタマイズするツールキットです。 詳しくは公式サイトのライブマニュアルをご覧ください。 Debianパッケージソースリポジトリ(VCS:Git) ライブビルド - git Debianパッケージソースリポジトリ(オンラインで閲覧可能) ライブビルド

<!-- source:en p9 unit:27 -->

### 4.1 関連コマンド {#41-related-commands}

<!-- source:en p9 unit:28 -->

lb config 現在のディレクトリに関連した設定ファイルと共に auto と config ディレクトリを作成し、 auto/config スクリプトを実行します。 lb は auto/clean スクリプトを実行します。

<!-- source:en p10 unit:29 -->

lb build config ディレクトリ内のさまざまな設定スクリプトに応じてシステムイメージを構築します。

<!-- source:en p10 unit:30 -->

### 4.2 ソフトウェアソース構成 {#42-software-source-configuration}

<!-- source:en p10 unit:31 -->

方法 1

<!-- source:en p10 unit:32 -->

```text
lb config --mirror-bootstrap http://mirrors.ustc.edu.cn/debian --mirror-chroot-
security http://mirrors.ustc.edu.cn/debian-security/ --mirror-chroot-backports
http://mirrors.ustc.edu.cn/debian-backports/
```

<!-- source:en p10 unit:33 -->

chrootミラー: --mirror-chroot、デフォルトでは、--mirror-bootstrap の値を使用して、または config/archives/your-repository.list.chroot をソースアドレスで作成します。 ソースは、ライブシステムの /etc/apt/sources.list.d/ ディレクトリに追加されます。 方法2

<!-- source:en p10 unit:34 -->

```text
lb config --mirror-binary http://mirrors.ustc.edu.cn/debian --mirror-binary-
security http://mirrors.ustc.edu.cn/debian-security/
```

<!-- source:en p10 unit:35 -->

あるいは、 config/archives/your-repository.list.binary ファイルをソースコードアドレスで作成します。

<!-- source:en p10 unit:36 -->

### 4.3 カスタマイズ システム パッケージ {#43-customizing-system-packages}

<!-- source:en p10 unit:37 -->

方法 1 は、カスタマイズ/パッケージリストディレクトリで必要なパッケージリストを配置し、xxx.list.chroot または XXX.list.binary という名前を付けます。 メソッド2は、パッケージリストを/usr/share/live/build/package-lists/の下のパッケージリストを指定するために --package-lists "XXX" オプションを使用します。 lb config を実行した後、このスクリプトのパラメーターに基づいて、config ディレクトリの下に 4 つの設定ファイルを作成します。バイナリ、ブートストラップ、chroot、および共通です。 lb build はこれらの 4 つの構成ファイルを読み込みますので、lb config の後の 4 つのファイル内のパラメータに特定の変更を加えることもできます。 auto/config では、設定パラメータが指定されています。例えば:

<!-- source:en p11 unit:38 -->

```text
set -e

echo "I: create configuration"
export LB_BOOTSTRAP_INCLUDE="apt-transport-https gnupg"
lb config  --mirror-bootstrap "http://mirrors.ustc.edu.cn/debian"  --mirror-
chroot "http://mirrors.ustc.edu.cn/debian"  --mirror-chroot-security
"http://mirrors.ustc.edu.cn/debian-security"  --mirror-binary
"http://mirrors.ustc.edu.cn/debian"  --mirror-binary-security
"http://mirrors.ustc.edu.cn/debian-security"  --apt-indices false  --apt-
recommends false  --apt-secure false  --architectures arm64  --archive-areas
'main contrib non-free'  --backports false  --binary-filesystem ext4  --binary-
images tar  --bootappend-live "hostname=linaro-alip username=linaro"  --
bootloader "syslinux"  --bootstrap-qemu-arch arm64  --bootstrap-qemu-static
/usr/bin/qemu-aarch64-static  --cache false  --chroot-filesystem none  --
compression gzip  --debootstrap-options "--variant=minbase --include=apt-
transport-https,gnupg"  --distribution bullseye  --gzip-options '-9 --rsyncable'
--iso-publisher 'Linaro; http://www.linaro.org/; linaro-dev@lists.linaro.org'  --
iso-volume 'Linaro Bullseye $(date +%Y%m%d-%H:%M)'  --linux-flavours none  --
linux-packages none  --mode debian  --security true  --system normal  --updates
true
```

<!-- source:en p11 unit:39 -->

#### 4.3.1 カスタムディレクトリ {#431-custom-directory}

<!-- source:en p11 unit:40 -->

ディレクトリとファイルには、config/ のディレクトリを含む。 config/binary_local-includes(生成されたイメージのルートディレクトリをrootとして) config/chroot_local-includes(rootとして対象システムのルートディレクトリ)

<!-- source:en p11 unit:41 -->

#### 4.3.2 ホック {#432-hooks}

<!-- source:en p11 unit:42 -->

ビルドの各フェーズが完了したら、config/対応のホックのスクリプトが実行されます。config/binary_local-hooks config/chroot_local-hooks ライブビルドの新しいバージョンは、ライブ/通常のディレクトリからパッチを取得します。

<!-- source:en p11 unit:43 -->

```text
customization/hooks/live/
├── 0001-setup_user_linaro.binary
├── 0002-add_linaro_to_groups.binary
├── 0003-check_sudoers_for_admin.binary
├── 0021-silence-systemd.binary
├── 0022-disable-systemd-services.binary
├── 0023-lightdm-autologin.binary
└── 0098-resolvconf.binary
```

<!-- source:en p12 unit:44 -->

## 5. .. Debianの事前コンパイルパッケージの紹介 {#5-introduction-to-debian-precompiled-packages}

<!-- source:en p12 unit:45 -->

```text
packages/
├── arm64/armhf
│   ├── blueman
│   ├── cheese
│   ├── chromium
│   ├── glmark2
│   ├── gst-plugins-bad1.0
│   ├── gst-plugins-base1.0
│   ├── gst-plugins-good1.0
│   ├── gst-plugins-ugly1.0
│   ├── gstreamer
│   ├── gst-rkmpp
│   ├── libdrm
│   ├── libdrm-cursor
│   ├── libmali
│   ├── libv4l
│   ├── mpp
│   ├── openbox
│   ├── pcmanfm
│   ├── pipewire
│   ├── rga
│   ├── rga2
│   ├── rkaiq
│   ├── rkisp
│   ├── rknpu2
│   ├── rktoolkit
│   ├── rkwifibt
│   ├── wayland
│   ├── weston
│   ├── wireplumber
│   └── xserver
```

<!-- source:en p12 unit:46 -->

### 5.1 ブルーマン {#51-blueman}

<!-- source:en p12 unit:47 -->

BluemanはGTK+ Bluetoothのマネージャーです。 Bluemanは、BlueZ APIを効率的に管理し、次のようなBluetooth管理タスクを簡素化できます。例えば、3G/EDGE/GPRS Connect/create Bluetoothネットワーク用のダイヤルアップ接続 入力デバイスを接続 オーディオデバイスを送受信、OBEX(オブジェクト交換) ペアリング プレコンパイルパッケージを使用してファイルを閲覧する:

<!-- source:en p13 unit:48 -->

```text
blueman/
├── blueman_2.3.5-2_arm64.deb
└── blueman-dbgsym_2.3.5-2_arm64.deb

packages-patches/blueman/
├── 0001-Blueman-Fix-DisplayPasskey-for-Keyboard.patch
└── 0002-Don-t-turn-off-the-bt-power.patch
```

<!-- source:en p13 unit:49 -->

Rockchipは、主にBluetoothデバイス(キーボードやスピーカーなど)が睡眠とウェイクアッププロセス中に発生した問題に対処するためにBluemanソフトウェアパッケージを更新しました。 また、サードパーティ製のBluetoothとWi-Fiソフトウェアは、/dev/rfkillインターフェイスを介してハードウェアモジュールの電力状況を制御することを試みています。 しかし、Rockchipプラットフォームはベンダーが標準でないドライバーを採用しており、特定の初期化手順を要求し、再電力化後に正常に機能しない場合があります。 そのため、SDKのスクリプトは、外部ソフトウェアからの干渉を回避するために、Wi-FiとBluetoothモジュールの電源および初期化プロセスを独立して管理する責任があります。

<!-- source:en p13 unit:50 -->

### 5.2 メディアプロセスプラットフォーム(MPP) {#52-media-process-platform-mpp}

<!-- source:en p13 unit:51 -->

Rockchipは、Rockchipシリーズに適用される汎用メディア処理ソフトウェアプラットフォームであるMedia Process Platform(MPP)と呼ばれるメディア処理ソフトウェアプラットフォームを提供します。 このプラットフォームは、アプリケーションソフトウェアからチップ関連の低レベルの処理の複雑性を抽象化し、異なるチップの違いをシールドし、統一されたビデオメディア処理インターフェイス(メディアプロセスインターフェース、MPIとして略称)でユーザーに提供することを目的としています。 MPPによって提供される機能は次のとおりです。 ビデオ解読 H.265/H.264/H.263/VP9/VP8/MPEG-4/MPEG-2/MPEG-1/VC1/MJPEG/AV1 のビデオ符号化 H.265/H.264/VP8/MJPEG のビデオ処理のビデオ コピー、スケーリング、色のスペース変換、 フィールドビデオのデインターレース(Deinterlace) デバッグが必要な問題が発生した場合は、次のログスイッチを有効にすることでより詳細なログ情報を得ることができます。

<!-- source:en p13 unit:52 -->

```text
export mpi_debug=1
export mpp_debug=1
export h264d_debug=1
export mpp_buffer_debug=2
```

<!-- source:en p13 unit:53 -->

デフォルトでは、MPPログは端末に直接出力されませんのでご注意ください。 端末でログを表示したい場合は、次の設定を行ってください。

<!-- source:en p13 unit:54 -->

```text
export mpp_syslog_perror=1
```

<!-- source:en p13 unit:55 -->

異なるカーネルバージョンのログスイッチをデバッグする: 4.19/5.10/6.1 カーネル(Linux 4.19 以降)の場合:

<!-- source:en p14 unit:56 -->

```text
echo 0x100 > /sys/module/rk_vcodec/parameters/mpp_dev_debug
cat /proc/kmsg
```

<!-- source:en p14 unit:57 -->

4.4カーネル(Linux 4.4)の場合:

<!-- source:en p14 unit:58 -->

```text
echo 0x100 > /sys/module/rk_vcodec/parameters/debug
cat /proc/kmsg
```

<!-- source:en p14 unit:59 -->

上記のコマンドを実行した後、カーネルの単一フレームエンコーディングとデコードの実行時間を見ることができます。これは、パフォーマンス評価やスッタリングやスムースに関する問題の分析に非常に役立ちます。 例えば、ログ情報は以下のように表示されます。

<!-- source:en p14 unit:60 -->

```text
rk_vcodec: fdf80200.rkvdec:0 session 2269:34 time: 14870 us hw 5430 us
rk_vcodec: fdf80200.rkvdec:0 session 2269:34 time: 13157 us hw 4132 us
rk_vcodec: fdf80200.rkvdec:0 session 2269:34 time: 12976 us hw 4098 us
rk_vcodec: fdf80200.rkvdec:0 session 2269:34 time: 11295 us hw 4070 us
...
```

<!-- source:en p14 unit:61 -->

詳細は、SDKの&lt;SDK&gt;/docs/Linux/MultimediaディレクトリにあるMPP開発文書を参照してください。 Debian に統合されたパッケージは、以下です。

<!-- source:en p14 unit:62 -->

```text
mpp/
├── librockchip-mpp-dev_1.5.0-1_arm64.deb
├── librockchip-mpp1-dbgsym_1.5.0-1_arm64.deb
├── librockchip-mpp1_1.5.0-1_arm64.deb
├── librockchip-vpu0-dbgsym_1.5.0-1_arm64.deb
├── librockchip-vpu0_1.5.0-1_arm64.deb
├── rockchip-mpp-demos-dbgsym_1.5.0-1_arm64.deb
└── rockchip-mpp-demos_1.5.0-1_arm64.deb
```

<!-- source:en p14 unit:63 -->

Debian システムでは、MPP は、Rockchipの自己開発の Rockit フレームワークと GStreamer などのサードパーティのマルチメディアフレームワークと統合し、堅牢なマルチメディア処理サポートを提供します。 注意:著作権や商用ライセンス制限のため、公式のLinux SDKはFFmpegのサポートを提供していません。

<!-- source:en p14 unit:64 -->

### 5.3 libv4l {#53-libv4l}

<!-- source:en p14 unit:65 -->

ハードウェアデコードを実装するために、Mpp でクロムブラウザをインターフェシングするための v4l2 プラグインです。 プレコンパイルパッケージ:

<!-- source:en p14 unit:66 -->

```text
libv4l/
...
├── libv4l-0_1.22.1-5_arm64.deb
├── libv4l-0-dbgsym_1.22.1-5_arm64.deb
├── libv4l2rds0_1.22.1-5_arm64.deb
├── libv4l2rds0-dbgsym_1.22.1-5_arm64.deb
├── libv4lconvert0_1.22.1-5_arm64.deb
```

<!-- source:en p15 unit:67 -->

```text
├── libv4lconvert0-dbgsym_1.22.1-5_arm64.deb
├── libv4l-dev_1.22.1-5_arm64.deb
├── libv4l-rkmpp_1.5.1-1.1_arm64.deb
├── libv4l-rkmpp-dbgsym_1.5.1-1.1_arm64.deb
├── v4l-utils_1.22.1-5_arm64.deb
└── v4l-utils-dbgsym_1.22.1-5_arm64.deb
```

<!-- source:en p15 unit:68 -->

サードパーティパッケージ v4l-utils には、次のパッチが必要です。

<!-- source:en p15 unit:69 -->

```text
├── 0001-libv4l2-Support-mmap-to-libv4l-plugin.patch
├── 0002-libv4l-mplane-Filter-out-multiplane-formats.patch
├── 0003-libv4l-add-V4L2_MEMORY_DMABUF-memory-support.patch
├── 0004-libv4l-mplane-plugin-add-exbuf_ioctl-for-dmabuf.patch
├── 0005-video-max-frame-change-from-32-to-64.patch
├── 0006-Support-builtin-v4l-plugins.patch
├── 0007-libv4l-Disallow-conversion-by-default.patch
```

<!-- source:en p15 unit:70 -->

libv4l-rkmpp をコンパイルし、libv4l 用のプラグインを mpp でインターフェイスします。

<!-- source:en p15 unit:71 -->

### 5.4 クロム {#54-chromium}

<!-- source:en p15 unit:72 -->

Debian に組み込まれた Chromium ブラウザは Yocto に基づいてコンパイルされます。

<!-- source:en p15 unit:73 -->

```text
chromium/
└── chromium-x11_126.0.6478.126_arm64/armhf.deb
```

<!-- source:en p15 unit:74 -->

クロムブラウザは、H264、VP8、VP9、AV1などのさまざまなビデオフォーマットをサポートしています。 バージョン105以降、H265ビデオフォーマットのサポートを追加しました。 現在、Debian システムでは、Chromium ビデオ ハードウェアのデコードのサポートが統合され、Chromium、V4L2 プラグイン、MPP 効率的なハードウェアデコードのカスタマイズされたバージョンで実装されています。 クロムのカスタマイズには、主に次の変更が含まれています。: クロムを変更して、v4l2 vda サポートを有効にします。また、関連するパッチを追加する v4l2 mpp プラグイン 欠点は次のとおりです。 解読はvp8、h264、h265、vp9、v1 bのみをサポートします。 プログラミングはvp8とh264 cのみに対応しています。 クロムのコンパイル(Yoctoコンパイルプロセスを完了するために)の変更が必要です。現在、Yocto、ビルドルートなどのシステムをサポートするChromiumのウェイランドパッチを提供します。 クロム版root@linaro-alip:~#クロム --versionのクロム126.0.6478.126の馬小屋

```text
root@linaro-alip:~# chromium --version
Chromium 126.0.6478.126 stable
```

<!-- source:en p16 unit:75 -->

### 5.5 のglmark2 {#55-glmark2}

<!-- source:en p16 unit:76 -->

```text
glmark2/
├── glmark2-data_2023.01+dfsg-1_all.deb
├── glmark2-drm-dbgsym_2023.01+dfsg-1_arm64.deb
├── glmark2-drm_2023.01+dfsg-1_arm64.deb
├── glmark2-es2-drm-dbgsym_2023.01+dfsg-1_arm64.deb
├── glmark2-es2-drm_2023.01+dfsg-1_arm64.deb
├── glmark2-es2-wayland-dbgsym_2023.01+dfsg-1_arm64.deb
├── glmark2-es2-wayland_2023.01+dfsg-1_arm64.deb
├── glmark2-es2-x11-dbgsym_2023.01+dfsg-1_arm64.deb
├── glmark2-es2-x11_2023.01+dfsg-1_arm64.deb
├── glmark2-wayland-dbgsym_2023.01+dfsg-1_arm64.deb
├── glmark2-wayland_2023.01+dfsg-1_arm64.deb
├── glmark2-x11-dbgsym_2023.01+dfsg-1_arm64.deb
└── glmark2-x11_2023.01+dfsg-1_arm64.deb
```

<!-- source:en p16 unit:77 -->

Glmark2は、GPUのベンチマークに用いられるOpenGL 2.0とES 2.0用のオープンソースベンチマークツールです。 オープンソースのコード Glmark2 は、Debian に特定のテスト用に統合されています。

<!-- source:en p16 unit:78 -->

```text
usr/local/bin/test_glmark2_*.sh
├── test_glmark2_fullscreen.sh  ### Full screen test
├── test_glmark2_normal.sh ### Default display resolution test at 800x600
├── test_glmark2_offscreen.sh ### Screenless test

root@linaro-alip:~# test_glmark2_normal.sh
arm_release_ver: g24p0-00eac0, rk_so_ver: 3
=======================================================
    glmark2 2023.01
=======================================================
    OpenGL Information
    GL_VENDOR:      ARM
    GL_RENDERER:    Mali-G610
    GL_VERSION:     OpenGL ES 3.2 v1.g24p0-
00eac0.98fbd14bd397c6bd1b57c689f07cf638
    Surface Config: buf=24 r=8 g=8 b=8 a=0 depth=24 stencil=0 samples=0
    Surface Size:   1080x1920 fullscreen
=======================================================
[build] use-vbo=false:
---
```

<!-- source:en p16 unit:79 -->

より多くの使用方法については、ヘルプを確認してください。

<!-- source:en p16 unit:80 -->

```text
root@linaro-alip:~# glmark2-es2 --help
A benchmark for Open GL (ES) 2.0

Options:
  -b, --benchmark BENCH  A benchmark or options to run: '(scene)?(:opt1=val1)*'
                         (the option can be used multiple times)
  -f, --benchmark-file F Load benchmarks to run from a file containing a
                         list of benchmark descriptions (one per line)
```

<!-- source:en p17 unit:81 -->

```text
(the option can be used multiple times)
    --validate         Run a quick output validation test instead of
                       running the benchmarks
    --data-path PATH   Path to glmark2 models, shaders and textures
                       Default: /usr/share/glmark2
    --frame-end METHOD How to end a frame [default,none,swap,finish,readpixels]
    --off-screen       Render to an off-screen surface
    --visual-config C  The visual configuration to use for the rendering
                       target: 'red=R:green=G:blue=B:alpha=A:buffer=BUF'.
                       The parameters may be defined in any order, and any
                       omitted parameters assume a default value of '1'
    --reuse-context    Use a single context for all scenes
                       (by default, each scene gets its own context)
-s, --size WxH         Size of the output window (default: 800x600)
    --fullscreen       Run in fullscreen mode (equivalent to --size -1x-1)
-l, --list-scenes      Display information about the available scenes
                       and their options
    --show-all-options Show all scene option values used for benchmarks
                       (only explicitly set options are shown by default)
    --run-forever      Run indefinitely, looping from the last benchmark
                       back to the first
    --annotate         Annotate the benchmarks with on-screen information
                       (same as -b :show-fps=true:title=#info#)
-d, --debug            Display debug messages
-h, --help             Display help
```

<!-- source:en p17 unit:82 -->

### 5.6 グラム-rkmpp {#56-gst-rkmpp}

<!-- source:en p17 unit:83 -->

GStreamer-Rockchipは、主にmppインターフェイスと交差するRockchipプラットフォーム用に適応したGStreamerに基づいて、オーディオおよびビデオコーデックミドルウェアです。 GStreamer-Rockchipの推奨パッケージは以下の通りです。

<!-- source:en p17 unit:84 -->

```text
gst-rkmpp/
├── gstreamer1.0-rockchip1-dbgsym_1.14-4_arm64.deb
└── gstreamer1.0-rockchip1_1.14-4_arm64.deb
```

<!-- source:en p17 unit:85 -->

### 5.7 GStreamerの特長 {#57-gstreamer}

<!-- source:en p17 unit:86 -->

GStreamerは、コアフレームワークとコアコンポーネントを含みます。 GStreamer 1.22.0 パッチは、関連するメモリ操作をより柔軟かつ効率的にし、ビデオループ再生の問題がスタックされるようにすることができるシステムメモリの一部として DMABUF を追加します。 関連するパッチは以下の通りです。

<!-- source:en p17 unit:87 -->

```text
├── 0001-filesrc-Fix-stopping-race-in-pull-mode.patch
├── 0002-HACK-gstpad-Add-1-sec-timeout-for-activation.patch
├── 0003-HACK-caps-Consider-dmabuf-subset-of-system-memory.patch
├── 0004-gst-launch-Fix-random-hang-when-EOS.patch
```

<!-- source:en p18 unit:88 -->

### 5.8 gst-plugins-base1.0 のプラグイン {#58-gst-plugins-base10}

<!-- source:en p18 unit:89 -->

gst1-plugins-base は GStreamer プロジェクトの一部で、さまざまなメディア処理機能をサポートする一連の基本プラグインを提供しています。 GStreamerのgst-plugins-baseの公式バージョンに基づいて、解読、再生、ビデオレンダリング、ユーザーインターフェイス管理、ファイルフォーマットのサポートなどの側面を最適化することにより、GStreamerベースのプラグインのパフォーマンス、互換性、および機能を強化します。 主な変更は、次の通りです。特定のデコーダがトップレベルのコンテナで排水された信号だけを出す制限を解除しました。 エンドシグナルの処理、最初の端のバッファのクリアを回避し、デッドロックの問題の修正、ビデオの状態遷移の改善など、Playbinとplaybin2の動作を改善しました。 特にxvimagesinkプラグインでDMABUFレンダーのサポートを追加しました。 映像変換器にRockchipRGA 2D加速度を使用 EGLImageが使えなくても、GluginプラグインでDMABUFの直接インポートを許可しました。 OpenGL のリファッチャで DirectDmabufExternal を優先的に使用できるようにしました。 NV12_10LE40などの特定のビデオフォーマットのサポートを追加しました。 xvimagesink でウィンドウのデコレーションを無効にすることを可能にします。 応用トップレベルのウィンドウ位置設定。 ビデオが準備されていないときに、赤色イベントを無視しました。 好みのオーディオとビデオ受信機のサポートを追加しました。 RIFFファイルのADPCMのビットレートを計算するエラーを修正しました。 デフォルトでQoS(Serviceの品質)を無効にすることを可能にします。 NV16_10LE40 の新しいビデオフォーマットに対応しました。 gst-plugins-base1.0-1.22.0 に関連するパッチは以下の通りです。

<!-- source:en p18 unit:90 -->

```text
gst1-plugins-base
├── 0001-Revert-decodebin-only-emit-drained-signal-when-top-c.patch
├── 0002-playbin2-send-one-about-to-finish-per-group.patch
├── 0003-playbin-do-not-drain-on-first-EOS.patch
├── 0004-playbin2-Fix-deadlock-when-hooking-about-to-finish-s.patch
├── 0005-playbin3-Fix-Qt-videoplayer-cannot-change-video-stat.patch
├── 0006-playbin2-Add-preferred-audio-video-sink.patch
├── 0007-HACK-xvimagesink-Support-dma-buffer-rendering.patch
├── 0008-video-converter-Support-rockchip-RGA-2D-accel.patch
├── 0009-HACK-gl-egl-allow-direct-dmabuf-import-when-unable-t.patch
├── 0010-glupload-dmabuf-prefer-DirectDmabufExternal-uploader.patch
├── 0011-videoconvert-Support-preferred-formats.patch
├── 0012-glupload-Support-NV12_10LE40-and-NV12-NV12_10LE40-NV.patch
├── 0013-xvimagesink-Defer-prepare-window-when-getting-zero-w.patch
├── 0014-riff-Fix-bps-caculation-error-for-ADPCM.patch
├── 0015-xvimagesink-Allow-disabling-decorations.patch
├── 0016-xvimagesink-Apply-toplevel-window-s-position.patch
├── 0017-xvimagesink-Ignore-expose-redraw-when-video-not-read.patch
```

<!-- source:en p19 unit:91 -->

```text
├── 0018-gl-x11-Honor-render-rectangle-for-toplevel-window.patch
├── 0019-gl-wayland-Honor-render-rectangle-for-toplevel-windo.patch
├── 0020-gl-x11-Allow-disabling-decorations-for-toplevel-wind.patch
├── 0021-gst-libs-Support-NV16_10LE40.patch
├── 0022-videodecoder-Allow-disabling-QoS-by-default.patch
```

<!-- source:en p19 unit:92 -->

### 5.9 の gst-plugins-bad1.0 {#59-gst-plugins-bad10}

<!-- source:en p19 unit:93 -->

gst1-plugins-bad1.0ディレクトリの下のパッチは、主にGStreamerの高度なプラグインセットの一連の改善と修正に焦点を当て、ビデオ処理、オーディオ処理、ウィンドウ管理、パフォーマンス最適化、互換性の強化などのさまざまな側面をカバーしています。 の主な変更は次のとおりです。H.265パーザーのVUI読み取りエラーを修正しました。 VC1の潜在的メモリリークの問題が特定の条件下で流れている問題を修正しました。 MPEGビデオパーサを個々のフレームに分割するためのサポート。 ウィンドウの位置、階層、透明性、モードの記入、同期モードなどのサポートを含むWaylandとKMS(カーネルモード設定)ウィンドウマネージャとの互換性と機能性を強化しました。 準備、表示、フルスクリーンの途中でWaylandウィンドウで複数の問題を修正しました。 大規模なギャップPCRグループを処理するためのMPEG-TSデマルチプレクサーのロジックを最適化しました。 特定の条件下でKMSウィンドウの共有リソースハンドルを二重閉鎖する潜在的な問題を修正しました。 NV12_10LE40、NV16_10LE40などのビデオフォーマットのサポートを追加しました。 破損したPCRストリームを無視するためのサポート。 Rockchipプラットフォームの特定最適化、Rockchipドライバの使用やHDRのサポートなど。 接続解除コネクターの選択を避け、モード設定のスケーリングとフルスクリーン特性のサポートなど、KMSウィンドウマネージャの改善。 バイナリ自動インサレーションを解析する際にJPEGパーサの使用を許可します。 ウェイランドウィンドウでDMABUFを使用するサポート 透明なビデオとタッチポインターのサポート。 の公式GStreamerバージョンのgst-plugins-badに基づいて、kmssinkやwaylandsinkなどの追加のプラグインが追加され、Rockchipプラットフォームのいくつかの機能と問題の修正に対応しました。 gst-plugins-bad1.0-1.22.0 のパッチは以下の通りです。

<!-- source:en p19 unit:94 -->

```text
gst1-plugins-bad
├── 0001-h265parser-Fix-read-vui-error.patch
├── 0002-interim-fix-vc1-stream-may-memory-leak-when-pending.patch
├── 0003-waylandsink-release-frame-callback-when-finalizing.patch
├── 0004-kmssink-Support-render-rectangle-for-plane.patch
├── 0005-kmssink-Request-window-handle.patch
├── 0006-waylandsink-Support-place-below-above.patch
├── 0007-waylandsink-Enable-changing-window-handle.patch
```

<!-- source:en p20 unit:95 -->

```text
├── 0008-kmssink-Support-setting-plane-zpos.patch
├── 0009-waylandsink-Support-setting-toplevel-window-position.patch
├── 0010-HACK-gstmpegvideoparse-Split-every-picture.patch
├── 0011-mpegtsdemux-Create-new-PCR-group-for-big-gap.patch
├── 0012-gstjpegparse-Allow-parsebin-to-use-it-for-autopluggi.patch
├── 0013-waylandsink-Drop-frame-when-window-not-ready.patch
├── 0014-waylandsink-Fix-random-crash.patch
├── 0015-camerabin2-Support-setting-default-filters.patch
├── 0016-waylandsink-Defer-prepare-window-when-getting-zero-w.patch
├── 0017-mpegts-Support-ignoring-broken-PCR-streams-by-defaul.patch
├── 0018-waylandsink-Fix-crash-when-setting-fullscreen-proper.patch
├── 0019-waylandsink-Support-window-layer-property.patch
├── 0020-waylandsink-Support-window-alpha-property.patch
├── 0021-waylandsink-Support-window-fill-mode-property.patch
├── 0022-HACK-kmssink-Open-drm-devnode-directly.patch
├── 0023-waylandsink-Use-create_immed-to-create-dmabuf.patch
├── 0024-waylandsink-Support-frame-sync-mode.patch
├── 0025-kmssink-Support-NV12_10LE40-and-NV12-NV12_10LE40-NV1.patch
├── 0026-waylandsink-Support-NV12_10LE40-and-NV12-NV12_10LE40.patch
├── 0027-waylandsink-Use-the-correct-video-info-to-access-all.patch
├── 0028-waylandsink-Prefer-to-use-waylandsink.patch
├── 0029-kmssink-Avoid-double-closing-shared-gem-handle.patch
├── 0030-kmssink-Support-ignoring-aspect-ratio.patch
├── 0031-kmssink-Support-setting-prefered-frame-syncing-mode.patch
├── 0032-waylandsink-Support-pointer-and-touch.patch
├── 0033-waylandsink-Parse-video-size-in-propose_allocation.patch
├── 0034-waylandsink-Wait-10s-for-toplevel-window-s-configure.patch
├── 0035-waylandsink-Fix-buffer-size-error-when-video-cropped.patch
├── 0036-HACK-waylandsink-Set-size-in-wl_subsurface_set_posit.patch
├── 0037-waylandsink-Support-transparent-video.patch
├── 0038-kmssink-Improve-monitor-and-plane-selection.patch
├── 0039-kmssink-Support-scaling-in-modesetting.patch
├── 0040-kmssink-Support-fullscreen-prop.patch
├── 0041-av1parser-Don-t-consider-unknown-metadata-OBUs-a-bit.patch
├── 0042-kmssink-Avoid-src-size-overflow.patch
├── 0043-waylandsink-Support-force-trying-dmabuf.patch
├── 0044-kmssink-Support-NV16_10LE40.patch
```

<!-- source:en p20 unit:96 -->

### 5.10 の gst プラウジン-good1.0 {#510-gst-plugins-good10}

<!-- source:en p20 unit:97 -->

主に、GStreamerの「良い」プラグインのV4l2、rga、およびRockchipプラットフォーム上の特定の機能と問題の修正に対応するためのその他のプラグインの適応に対処するgst1-plugins-good1.0ディレクトリ内のパッチ。 メインの修正は、RockchipRGA 2Dアクセラレータのサポートを追加して、ビデオのフラッピング処理を行います。 デフォルトのビデオデバイスの設定をサポート 利用できないRockchipのビデオソースをフィルタリングします。 ビデオキャプチャの解像度の最大化をサポート より多くのフレームバッファをサポートする VIDEO_MAX_FRAME 限界を増加させました。 V4L2 のバッファ数を最小限に設定するためのサポート バッファ共有の設定をサポート

<!-- source:en p21 unit:98 -->

V4L2 ソースのパフォーマンスを向上させるために、バッファキャッシュのクリーニングを回避するためのサポート。 gst-plugins-good1.0-1.22.0 のパッチは以下の通りです。

<!-- source:en p21 unit:99 -->

```text
gst1-plugins-good/
├── 0001-qtdemux-don-t-skip-the-stream-duration-longer-than-3.patch
├── 0002-HACK-flacparse-Handle-metadata-127.patch
├── 0003-autodetect-Add-preferred-for-autovideosink-autoaudio.patch
├── 0004-v4l2-Support-preferred-formats.patch
├── 0005-video-flip-Support-Rockchip-RGA-2D-accel.patch
├── 0006-v4l2src-Support-setting-default-device.patch
├── 0007-v4l2src-Filter-out-unavailable-RK-sources.patch
├── 0008-v4l2src-Support-setting-max-resolution.patch
├── 0009-matroska-demux-parse-Disable-QoS-lace-skipping-by-de.patch
├── 0010-v4l2-Increase-VIDEO_MAX_FRAME-to-64.patch
├── 0011-v4l2-Support-setting-v4l2-min-buffers.patch
├── 0012-v4l2-Support-disabling-buffer-sharing.patch
```

<!-- source:en p21 unit:100 -->

### 5.11 libdrmの特長 {#511-libdrm}

<!-- source:en p21 unit:101 -->

LIBDRM公式バージョンに基づいて、主な変更は次のとおりです。 デフォルトでは、RockchipDRMデバイスを開きます。 デフォルトでは、認証DRM APIを、drmGetBusid、drmSetBusid、drmGetMagic、drmAuthMagic、drmSetInterfaceVersion、drmSetMaster、drmDropMasterなどのバイパスします。 LIBDRMは、DRIプロトコルを介してカーネルと通信するためのユーザースペースアプリケーション(Mesaや2Dドライバなど)を介したクロスドライバーミドルウェアです。 下記のDRM構造図を参照してください。

<!-- source:en p22 unit:102 -->

![libdrm(リブダーム)](/docs/rockchip-debian/assets/en-p022-figure-01.webp)

<!-- source:en p22 unit:103 -->

推奨ライブラリのlibdrmパッケージは以下の通りです。

<!-- source:en p22 unit:104 -->

```text
libdrm
├── libdrm2_2.4.114-1_arm64.deb
├── libdrm2-dbgsym_2.4.114-1_arm64.deb
├── libdrm-common_2.4.114-1_all.deb
├── libdrm-dev_2.4.114-1_arm64.deb
├── libdrm-tests_2.4.114-1_arm64.deb
└── libdrm-tests-dbgsym_2.4.114-1_arm64.deb
```

<!-- source:en p22 unit:105 -->

パッチは以下の通りです。

<!-- source:en p22 unit:106 -->

```text
├── 0001-tests-meson.build-disable-nouveau-tests-for-static-b.patch
├── 0002-modetest-Speed-up-dumping-info.patch
├── 0003-HACK-Open-Rockchip-drm-device-by-default.patch
├── 0004-HACK-Bypass-auth-APIs-by-default.patch
```

<!-- source:en p22 unit:107 -->

### 5.12 libdrm-cursor の {#512-libdrm-cursor}

<!-- source:en p22 unit:108 -->

本パッケージは、主にRK3566/RK3568のAFBCレイヤーのみの問題に使用されます。このパッケージは、マウスレイヤーではなく、マウスレイヤーとしてオーバーレイの使用をサポートしています。 AFBC形式のオーバーレイレイヤーの表示に対応 マウスが境界限界を超えた異常な状況の処理。

<!-- source:en p23 unit:109 -->

drm-cursorの構成機能は、以下です。

<!-- source:en p23 unit:110 -->

```text
$cat /etc/drm-cursor.conf

# Configure file for libdrm-cursor.
#
#debug=
# log-file=
# hide=1 # hide cursors
# atomic=0 # disable atomic drm API
# max-fps=60
# allow-overlay=1 # allowing overlay planes
# prefer-afbc=0 # prefer plane with AFBC modifier supported
# num-surfaces=8 # num of egl surfaces to avoid edge moving corruption
# prefer-plane=65
# prefer-planes=61,65
# crtc-blocklist=64,83
```

<!-- source:en p23 unit:111 -->

デフォルトログは、libdrm-cursorの/var/log/drm-cursor.log Precompiledパッケージに次のものがあります。

<!-- source:en p23 unit:112 -->

```text
libdrm-cursor/
├── libdrm-cursor-dbgsym_1.4.1-1_arm64.deb
├── libdrm-cursor-dev_1.4.1-1_arm64.deb
└── libdrm-cursor_1.4.1-1_arm64.deb
```

<!-- source:en p23 unit:113 -->

### 5.13 libmaliの {#513-libmali}

<!-- source:en p23 unit:114 -->

libmaliはARM Mali GPUシリーズのソフトウェア開発キットです。 Rockchip は、開発プロセスを合理化するために、一連の事前コンパイル済みの libmali Debian パッケージを提供します。 Mali GPUは、オープン規格に準拠したグラフィックアクセラレーションプラットフォームで、2Dと3Dグラフィックスレンダリングをサポートし、GPU(GPGPU)の汎用コンピューティングをサポートします。 RockchipLinuxシステムにおけるGPUサポートには、OpenGL ES 1.1、2.0、3.2 Vulkan 1.0、1.1 OpenCL 2.0 の以下の API が含まれます。OpenGL ESがサポートされていますが、OpenGL APIはサポートされていません。 ソフトウェアパッケージの名前は、この規則に従います:GPUモデル - ソフトウェアバージョン - ハードウェアバージョン(r1p0などの区別した場合、RK3288とRK3288wの間で区別する) - コンパイルオプション。 コンパイルオプションに関しては、以下の点に注意して下さい: 接尾辞のないバージョンは x11-gbm で、GBM は DRM 構成に基づくメモリ管理機構であり、ELGFS プログラムに適したもので、X11 や Wayland 表示サービスに依存しません。 WaylandとWayland-gbmバージョンは、Wayland display環境に使用されます。

<!-- source:en p24 unit:115 -->

dummyバージョンは、主にロックマルチメディア開発環境に使用されます。 異なるチッププラットフォームは、さまざまな種類のAPIをサポートし、特定の情報は各チップマニュアルを参照する必要があります。

<!-- source:en p24 unit:116 -->

```text
libmali/
├── libmali-valhall-g610-g13p0-dummy-dbgsym_1.9-1_arm64.deb
├── libmali-valhall-g610-g13p0-dummy_1.9-1_arm64.deb
├── libmali-valhall-g610-g13p0-gbm-dbgsym_1.9-1_arm64.deb
├── libmali-valhall-g610-g13p0-gbm_1.9-1_arm64.deb
├── libmali-valhall-g610-g13p0-wayland-gbm-dbgsym_1.9-1_arm64.deb
├── libmali-valhall-g610-g13p0-wayland-gbm_1.9-1_arm64.deb
├── libmali-valhall-g610-g13p0-x11-gbm-dbgsym_1.9-1_arm64.deb
├── libmali-valhall-g610-g13p0-x11-gbm_1.9-1_arm64.deb
...
```

<!-- source:en p24 unit:117 -->

### 5.14 RGA(RGA) {#514-rga}

<!-- source:en p24 unit:118 -->

RockchipRGAは独立した2Dラスターグラフィックアクセラレーションユニットです。 点/線画、画像スケーリング、回転、ビットマップ、画像構成など、2Dグラフィック操作を加速します。 コンパイル済みのパッケージは以下の通りです。 RGA は RK カーネル 4.4 と他の古いバージョンに適しています。主に linux-rga リポジトリの im2d ブランチに対応しています。 RGA2はRKカーネル4.19、5.1、6.1、およびその他の新しいバージョンに適しており、主にlinux-rgaリポジトリのmulti_rga_im2d_apiブランチに対応しています。

<!-- source:en p24 unit:119 -->

```text
rga/
├── librga-dev_2.1.0-1_arm64.deb
├── librga2-deb
└── librga2_2.1.0-1_arm64.deb

rga2
├── librga2_2.2.0-1_arm64.deb
├── librga2-dbgsym_2.2.0-1_arm64.deb
└── librga-dev_2.2.0-1_arm64.deb
```

<!-- source:en p24 unit:120 -->

### 5.15 の Openbox {#515-openbox}

<!-- source:en p24 unit:121 -->

Openboxは軽量X11ウィンドウマネージャです。 改善は、Openboxウィンドウマネージャの公式バージョンに作られています。アウトラインの動きのサポートを追加し、動きの間隔を制限します。

<!-- source:en p25 unit:122 -->

```text
Modify /home/linaro/.config/openbox/lxde-rc.xml to wireframe, change the
drawContents content:
<drawContents>yes</drawContents> to <drawContents>no</drawContents>

Set moveInterval to limit the interval of window movement:
<moveInterval>50</moveInterval>
```

<!-- source:en p25 unit:123 -->

詳細は、Openbox Precompiledパッケージを参照してください。

<!-- source:en p25 unit:124 -->

```text
openbox/
└── openbox_3.6.1-10_arm64.deb
```

<!-- source:en p25 unit:125 -->

### 5.16 pcmanfm {#516-pcmanfm}

<!-- source:en p25 unit:126 -->

LXDE(軽量X11デスクトップ環境)などの軽量デスクトップ環境に主に使用した軽量ファイルマネージャです。 公式版に基づいてアウトラインのサポートを追加します。 推奨パッケージは以下の通りです。

<!-- source:en p25 unit:127 -->

```text
pcmanfm/
├── pcmanfm_1.3.2-1_arm64.deb
└── pcmanfm-dbgsym_1.3.2-1_arm64.deb
```

<!-- source:en p25 unit:128 -->

### 5.17 パイプワイヤー {#517-pipewire}

<!-- source:en p25 unit:129 -->

Pipewireは、オープンソースのマルチメディアサービスフレームワークで、モダンなLinuxシステム向けに柔軟で低レイテンシブルなオーディオとビデオパイプラインを提供できるように設計しています。 より現代的で効率的なソリューションを提供するPulseAudioおよびJACK Audio Connection Kitなどの古いマルチメディアフレームワークを交換する目的で設計されています。 パイプワイヤーパッケージのアップデートは、Debian 12の公式版で録音ノイズの問題のため主に行われています。詳細は公式バグを参照してください。 推奨パッケージは以下の通りです。

<!-- source:en p25 unit:130 -->

```text
pipewire/
└── libspa-0.2-modules_0.3.65-3+deb12u1_arm64.deb
```

<!-- source:en p25 unit:131 -->

### 5.18 ワイヤプラグ {#518-wireplumber}

<!-- source:en p25 unit:132 -->

WirePlumberは、PipeWireフレームワーク上に構築されたオープンソースのオーディオとビデオルーティングツールです。 音声とビデオストリームの処理に柔軟に対応できるパイプラインシステムです。 正式版変更は、主に自動音切替機能の適応を目的としています。 推奨パッケージは以下の通りです。

<!-- source:en p26 unit:133 -->

```text
wireplumber/
├── gir1.2-wp-0.4_0.4.13-1_arm64.deb
├── libwireplumber-0.4-0_0.4.13-1_arm64.deb
├── libwireplumber-0.4-0-dbgsym_0.4.13-1_arm64.deb
├── libwireplumber-0.4-dev_0.4.13-1_arm64.deb
├── wireplumber_0.4.13-1_arm64.deb
├── wireplumber-dbgsym_0.4.13-1_arm64.deb
└── wireplumber-doc_0.4.13-1_all.deb
```

<!-- source:en p26 unit:134 -->

### 5.19 Rockchip自動画像品質 {#519-rockchip-automatic-image-quality}

<!-- source:en p26 unit:135 -->

フルネームのRockchip自動イメージの質は、自動的にイメージ信号プロセッサーを調節します。 主にRK3588、RK3576、RK356Xおよび他の破片のようなISP2.xの破片のために適したカメラ3Aの効果を、採用します。 推奨パッケージは以下の通りです。

<!-- source:en p26 unit:136 -->

```text
rkaiq/
├── camera_engine_rkaiq_rk3562_arm64.deb ##Suitable for RK3562 series chips
├── camera_engine_rkaiq_rk3568_arm64.deb ##Suitable for RK3566/RK3568 series
chips
├── camera_engine_rkaiq_rk3576_arm64.deb ##Suitable for RK3576 series chips
└── camera_engine_rkaiq_rk3588_arm64.deb ##Suitable for RK3588 series chips
```

<!-- source:en p26 unit:137 -->

### 5.20 rkispの {#520-rkisp}

<!-- source:en p26 unit:138 -->

フルネームのRockchip画像信号プロセッサ、イメージ信号プロセッサ。 それは主にカメラ3Aの効果を達成し、RK3288、RK3399、RK3326、PX30、等のようなISP1.Xの破片のために適しています。 事前にコンパイルされたパッケージは以下の通りです。

<!-- source:en p26 unit:139 -->

```text
rkisp/
└──  camera_engine_rkisp_v2.3.0_arm64.deb
```

<!-- source:en p26 unit:140 -->

### 5.21 クルンプ2 {#521-rknpu2}

<!-- source:en p26 unit:141 -->

正式名称 Rockchip 神経処理ユニット、ニューラルネットワーク処理ユニット。 RKNPU は、最初に、RKNN-Toolkit2 ツールをコンピュータ上で実行し、訓練されたモデルを RKNN 形式モデルに変換し、開発ボード上のデプロイに RKNN C API または Python API を使用する必要があります。 RKNNソフトウェアスタックは、ユーザーがすぐにAIモデルをRockchipにデプロイすることができます。 現在、RK356X、RK3576、RK3588などのチップに使用できます。 統合パッケージは以下の通りです。

<!-- source:en p26 unit:142 -->

```text
rknpu2/
└── rknpu2.tar
```

<!-- source:en p27 unit:143 -->

### 5.22 rkwifibtの {#522-rkwifibt}

<!-- source:en p27 unit:144 -->

Rockchipプラットフォームに基づくWIFI-BT関連のモジュールをデバッグし、ファームウェア、ツール、構成ファイルなどを含みます。 推奨パッケージは以下の通りです。

<!-- source:en p27 unit:145 -->

```text
rkwifibt/
├── rkwifibt-broadcom-firmware_1.0.0-1_arm64.deb
├── rkwifibt-dev-tools-dbgsym_1.0.0-1_arm64.deb
└── rkwifibt-dev-tools_1.0.0-1_arm64.deb
```

<!-- source:en p27 unit:146 -->

### 5.23 rktoolkitの使い方 {#523-rktoolkit}

<!-- source:en p27 unit:147 -->

rktoolkitは、io/update/vendor_storage/modetest/stressapptest/memtester/vendor_storageなどのツールを含む、Rockchip用の専用のツールキットです。

<!-- source:en p27 unit:148 -->

```text
rktoolkit/
├── rktoolkit_1.0.0-1_arm64.deb
└── rktoolkit-dbgsym_1.0.0-1_arm64.deb
```

<!-- source:en p27 unit:149 -->

### 5.24 Xサーバー {#524-x-server}

<!-- source:en p27 unit:150 -->

Xサーバは、Linuxシステム内のグラフィカルインターフェイスサーバーの短縮式です。 XFCE、KDE、GNOMEなどの一般的なLinuxデスクトップ環境はすべてXサーバでサポートされています。 現在、Debian は軽量 LXDE/XFCE デスクトップ環境を使用します。 Linux で利用可能なさまざまなデスクトップ環境とウィンドウマネージャの比較は次のとおりです。

<!-- source:en p28 unit:151 -->

| デスクトップ環境/窓マネージャ | 記憶使用法 | CPU の使用法 | タイプ |
| --- | --- | --- | --- |
| ケード 4.6 | 363MB | 4% | デスクトップ環境 |
| ユニバース | 271MB | 14% | デスクトップ環境 |
| ギノメ 3 | 193MB | 10% | デスクトップ環境 |
| ギノメ 2.x | 191MB | 1% | デスクトップ環境 |
| XFCE 4.8 の特長 | 144MB | 10% | デスクトップ環境 |
| LXDE | 85MB | 10% | デスクトップ環境 |
| アイスWM | 85MB | 2% | デスクトップ環境 |
| 啓発(E17規格) | 72MB | 1% | ウィンドウマネージャ |
| フラックスボックス | 69MB | 1% | ウィンドウマネージャ |
| オープンソース | 60MB | 1% | ウィンドウマネージャ |
| JWM | 58MB | 1% | ウィンドウマネージャ |

<!-- source:en p28 unit:152 -->

Rockchip は、X Server の拡張機能を提供します。指定グラフィックスカード: ユーザーがグラフィックカードや統合グラフィックスを手動で指定できるようにします。 出力クラスセクションでは、自動列挙による異常表示を防ぐため、主軸GPUに「Rockchip」ドライバーを使用した装置が指定されています。 ハードウェアアクセラレーション: グラマーやエクセルのモードに対応。 Gramor は、レンダリング構成に GPU を使用します。, exa は、レンダリング構成の Rockchip RGA 2D ハードウェアを使用します。 (exa はデフォルトでコメントアウトされ、使用に推奨されません). これらの設定は、/etc/X11/xorg.conf.d/20-modesetting.confファイルで通常設定されます。 涙防止:フリップFBを「横」にすることで、涙の予防は画面の涙を避けるために常に有効になっていますが、これは最大50%のパフォーマンス損失につながる可能性があります。 パフォーマンス最適化:コメントアウト MaxFlipRate オプションを使用して、リフレッシュレートとフレームをドロップしてパフォーマンス損失を削減できます。 EDID 無効:

<!-- source:en p29 unit:153 -->

モニターのEDID情報が不正確であるときに通常使用される「true」に設定するEDIDは、通常無効にします。 ガンマ補正: UseGammaLUT を有効にすると、ガンマ補正の検索テーブル(LUT)の使用が色表示を改善できます。 バーチャル スクリーンのサイズ:コメントアウトの VirtualSize オプションは、VOP ハードウェアによってスケールアップされる仮想画面サイズを設定するために使用できます。 物理的な表示パディング:コメントアウトのパディングオプションは、画面エッジの周りの空白領域を調整するために物理的ディスプレイ用のパディングを設定するために使用することができます。 スクリーンとモニター設定: デフォルト画面とモニターを定義し、あらかじめ定義されたデバイスと関連付け、デフォルトの回転モードを「normal」に設定します。 ユーザーは、設定ファイル内の回転オプションを介して、画面を通常の(normal)、左(left)、右(right)、その他の回転モードに設定できます。 特定の設定ファイルは以下のとおりです。

<!-- source:en p29 unit:154 -->

```text
### Use Rockchip DRM driver
Section "OutputClass"
    Identifier  "RockchipDRM"
    MatchDriver "rockchip"
    Option      "PrimaryGPU"     "yes"
EndSection

Section "Device"
    Identifier  "Rockchip Graphics"
    Driver      "modesetting"

### Use Rockchip RGA 2D HW accel
#    Option      "AccelMethod"    "exa"

### Use GPU HW accel
    Option      "AccelMethod"    "glamor"

    Option      "DRI"            "2"

### Set to "always" to avoid tearing, could lead to up 50% performance loss
    Option      "FlipFB"         "always"

### Limit flip rate and drop frames for "FlipFB" to reduce performance lost
#    Option      "MaxFlipRate"    "60"

    Option      "NoEDID"         "true"
    Option      "UseGammaLUT"    "true"

### Set virtual screen size (scaled by VOP hardware)
#    Option "VirtualSize" "DSI-1:600x1080"
```

<!-- source:en p30 unit:155 -->

```text
### Set physical display paddings <top,bottom,left,right>
#    Option "Padding" "DSI-1:180,300,300,540"

EndSection

Section "Screen"
    Identifier  "Default Screen"
    Device      "Rockchip Graphics"
    Monitor     "Default Monitor"
EndSection

### Valid values for rotation are "normal", "left", "right"
Section "Monitor"
    Identifier  "Default Monitor"
    Option      "Rotate"         "normal"
EndSection
```

<!-- source:en p30 unit:156 -->

推奨パッケージは以下の通りです。

<!-- source:en p30 unit:157 -->

```text
Debian10 xserver/
├── xserver-common_1.20.4-1+deb10u3_all.deb
├── xserver-xorg-core-dbgsym_1.20.4-1+deb10u3_arm64.deb
├── xserver-xorg-core_1.20.4-1+deb10u3_arm64.deb
├── xserver-xorg-dev_1.20.4-1+deb10u3_arm64.deb
├── xserver-xorg-legacy-dbgsym_1.20.4-1+deb10u3_arm64.deb
└── xserver-xorg-legacy_1.20.4-1+deb10u3_arm64.deb

Debian11 xserver/
├── xserver-common_1.20.11-1_all.deb
├── xserver-xorg-core-dbgsym_1.20.11-1_arm64.deb
├── xserver-xorg-core_1.20.11-1_arm64.deb
├── xserver-xorg-dev_1.20.11-1_arm64.deb
├── xserver-xorg-legacy-dbgsym_1.20.11-1_arm64.deb
└── xserver-xorg-legacy_1.20.11-1_arm64.deb

Debian12 xserver/
├── xserver-common_21.1.7-3_all.deb
├── xserver-xorg-core-dbgsym_21.1.7-3_arm64.deb
├── xserver-xorg-core_21.1.7-3_arm64.deb
├── xserver-xorg-dev_21.1.7-3_arm64.deb
├── xserver-xorg-legacy-dbgsym_21.1.7-3_arm64.deb
└── xserver-xorg-legacy_21.1.7-3_arm64.deb
```

<!-- source:en p30 unit:158 -->

起動ログは /var/log/Xorg* にあります。 下記の方法でXserverの特定のバージョンを確認することができます。

<!-- source:en p30 unit:159 -->

```text
root@linaro-alip:~# cat /var/log/Xorg.0.log |grep "X.Org X Server"
X.Org X Server 1.20.11
```

<!-- source:en p30 unit:160 -->

Rockchip の対応する変更は、次の方法を用いて確認することができます。

<!-- source:en p31 unit:161 -->

```text
root@linaro-alip:~# cat /var/log/Xorg.0.log |grep xorg-server
[    26.786] xorg-server f805fe554 modesetting: Filter out invalid format
modifiers (https://www.debian.org/support)
```

<!-- source:en p31 unit:162 -->

### 5.25 ウェストン {#525-weston}

<!-- source:en p31 unit:163 -->

WestonはWaylandプロトコル、オープンソース表示サーバーに基づくリファレンス・実装です。 公式版に基づく変更は、次のようにします。 ダイナミックスクリーンの状態管理(解像度、回転、電源オン/オフ、フリーズ、位置) 設定可能なマウスサイズ、ネイティブマウスは高解像度画面であまり小さいです デスクトップアイコン 効率的なVNC画面共有 ミラーモード サポート ユーザーレベルの仮想VTサポート トリミング画面のアニメーション 推奨パッケージのブート:

<!-- source:en p31 unit:164 -->

```text
weston/
├── libweston-10-0_10.0.1-1_arm64.deb
├── libweston-10-0-dbgsym_10.0.1-1_arm64.deb
├── libweston-10-dev_10.0.1-1_arm64.deb
├── weston_10.0.1-1_arm64.deb
└── weston-dbgsym_10.0.1-1_arm64.deb
```

<!-- source:en p31 unit:165 -->

### 5.26 ウェイランド {#526-wayland}

<!-- source:en p31 unit:166 -->

Waylandは、従来のX Window System(広くX11として知られる)に高度な代替手段を提供する新しいオープンソースディスプレイプロトコルです。 最新版の公式版をベースに、ウェイランド・エッセンブルのサポートやウェイランド・クライアントのソケット・ウェイト機能の追加など、主要な機能強化を実施しました。 推奨パッケージは以下の通りです。

<!-- source:en p31 unit:167 -->

```text
wayland
├── libwayland-bin_1.21.0-1_arm64.deb
├── libwayland-client0_1.21.0-1_arm64.deb
├── libwayland-cursor0_1.21.0-1_arm64.deb
├── libwayland-dev_1.21.0-1_arm64.deb
├── libwayland-egl1_1.21.0-1_arm64.deb
├── libwayland-egl-backend-dev_1.21.0-1_arm64.deb
└── libwayland-server0_1.21.0-1_arm64.deb
```

<!-- source:en p32 unit:168 -->

## 6. .. Debian開発の基礎スキル {#6-basic-skills-for-debian-development}

<!-- source:en p32 unit:169 -->

### 6.1 Debianパッケージを再構築する {#61-restructuring-debian-packages}

<!-- source:en p32 unit:170 -->

Debian サードパーティ パッケージの変更と再パッケージの手順は次のとおりです。apt-get build-dep &lt;pkg&gt; ## ビルド依存関係 apt ソース &lt;pkg&gt; ## パッケージのソースコードをダウンロード &lt;pkg&gt; git 作成してパッチを適用 dpkg-package -bb -uc -us -d ## 再パッケージとコンパイル たとえば: Xserver パッケージを変更し、deb を変更して再パッケージする、メソッドは /etc/apt/sources.list が deb-src を有効にしているか確認するためにNote を次のようにします。また、apt update でソースを更新します。

<!-- source:en p32 unit:171 -->

```text
- Install build dependencies
`apt-get build-dep xorg-server-source`

- Download Xorg-xserver source code
`apt source xorg-server-source`

- Create git and apply patches
$ cd xorg-server_*
$ git init && git add .
$ git commit -s "xxxxx"

- Start compiling and packaging deb
dpkg-buildpackage -b -uc -us -d
```

<!-- source:en p32 unit:172 -->

### 6.2 Debian Docker 建設 {#62-debian-docker-construction}

<!-- source:en p32 unit:173 -->

PC環境でDockerのコンパイル関連ソースコードを構築し、システムへの容易な統合のためにデブにパッケージ化を支援します。 特定の参照については、&lt;SDK&gt;/docs/en/Linux/Docker/Rockchip_Developer_Guide_Debian_Docker_EN.pdfを参照してください。

<!-- source:en p32 unit:174 -->

### 6.3 Debianの仕切り管理 {#63-debian-partition-management}

<!-- source:en p32 unit:175 -->

Debian システムでは、起動時に rootfs/oem/userdata をチェック、サイズ変更、マウントなどのパーティション処理をサポートしています。 システムにresize-all.serviceに関連するサービスが追加され、さまざまなフォーマットのパーティションのリサイズ機能をサポートしています。

<!-- source:en p33 unit:176 -->

システムサービスは /lib/systemd/system/resize-all.service にあり、メイン実行ファイルには /usr/bin/resize-helper と /usr/bin/disk-helper があります。 デバッグログは /var/log/resize-all.log に、例えば:

<!-- source:en p33 unit:177 -->

```text
root@linaro-alip:~# cat /var/log/resize-all.log
Start resizing all internal mounted partitions
Log saved to /var/log/resize-all.log
[19]: Handling /dev/sda8 /userdata ext4 rw,relatime,stripe=128
[18]: Handling /dev/sda7 /oem ext4 rw,relatime
[0]: Handling /dev/sda6 / ext4 rw,relatime
[19]: Already resized /dev/sda8(ext4)
[18]: Already resized /dev/sda7(ext4)
[0]: Already resized /dev/sda6(ext4)
```

<!-- source:en p33 unit:178 -->

パーティションのマウントに関しては、通常のカーネルのcmdline root=PARTUID=614e0000-0000はrootfsによってルートディレクトリにマウントされ、oem/userdataは起動時にシステムがマウントを処理する/etc/fstabで書かれています。

<!-- source:en p33 unit:179 -->

```text
root@linaro-alip:/# cat /etc/fstab
/* <file system> <mount point>   <type>  <options>       <dump>  <pass> */
proc    /proc   proc    defaults        0 0
devtmpfs        /dev    devtmpfs        defaults        0 0
devpts  /dev/pts        devpts  mode=0620,ptmxmode=0666,gid=5   0 0
tmpfs   /dev/shm        tmpfs   nosuid,nodev,noexec     0 0
sysfs   /sys    sysfs   defaults        0 0
debugfs /sys/kernel/debug       debugfs defaults        0 0
pstore  /sys/fs/pstore  pstore  defaults      0 0
PARTLABEL=oem   /oem    ext4    defaults      0 2
PARTLABEL=userdata      /userdata       ext4  defaults  0 2

File system: Device name or UUID, or the path of a network file system (NFS).
Mount point: The mount point of the file system, such as / or /mnt/mydrive.
File system type: Such as ext4, ntfs, swap, etc.
Mount options: Options used when mounting, such as defaults, ro (read-only),
noatime, etc. Multiple options are separated by commas.
dump: This field is used for the dump command, usually set to 0, indicating no
backup is needed.
pass: This field is used for the fsck command, the number indicates the order of
fsck checking. The root file system is usually 1, other file systems are 2, set
to 0 means no check.
```

<!-- source:en p33 unit:180 -->

### 6.4 Debianのグラフィック適応ソリューション {#64-debian-graphical-adaptation-solutions}

<!-- source:en p33 unit:181 -->

現在、ディスプレイアーキテクチャは主にX11とWaylandをサポートしています。主な組み合わせは以下の通りです。X11システム用のデフォルト適応の組み合わせ:

<!-- source:en p33 unit:182 -->

```text
xfce4/lxde + xserver + lightdm
```

<!-- source:en p33 unit:183 -->

ウェイランドシステム用のデフォルト適応の組み合わせ:

<!-- source:en p34 unit:184 -->

```text
Weston+Wayland or gnome + Wayland + gdm3
```

<!-- source:en p34 unit:185 -->

#### 6.4.1 ディスプレイアーキテクチャ適応計画 {#641-display-architecture-adaptation-plan}

<!-- source:en p34 unit:186 -->

X11/Xserver の現在のペアリングは、LXDE/XFCE のような軽量デスクトップ環境で、デスクトップマネージャは lightdm を使用します。 GNOMEは、主にウェイランドディスプレイサーバプロトコルと組み合わせて動作し、gdm3デスクトップマネージャで構成されているメインストリームデスクトップ環境として。 ウェイランド関連の実証プログラムをテストするには、Downonデスクトップ環境に切り替えることができます。これは、D buildroot または Yocto を SDK で構築したデスクトップシステムと同じです。

<!-- source:en p34 unit:187 -->

#### 6.4.2 ウィンドウ管理適応ソリューション {#642-window-management-adaptation-solutions}

<!-- source:en p34 unit:188 -->

Openbox のOpenboxプロジェクトは、標準に完全に準拠した高速で軽量で、非常に拡張可能なウィンドウマネージャです。 Openbox 3シリーズは、以前の同様のソフトウェアから任意のコードを継承しないまったく新しいウィンドウマネージャです。ただし、Blackboxと似ています(Openbox 2シリーズのコードは、ブラックボックス0.65.0に基づいています)。 Openbox はスタンドアローンの動作環境として使用できます。また、KDE や Gnome などのデスクトップ環境のデフォルトウィンドウマネージャを置き換えるウィンドウマネージャーとしても使用できます。 KWin KWinはX Windowシステムにウィンドウマネージャです。 スタンドアローンやデスクトップ環境で使用できるのはKDesktop Environment(KDE)の一部です。 KDE 4では、KWinはコンポジションモードとOpenGLのサポートを追加しました。 Xfwm Xfwm4 は Xfce4 のネイティブ・ウィンドウ・マネージャーです。 .xpm 形式の画像を使用する、シンプルで柔軟なピクセルベースのテーマエンジンを使用します。 Xfwm4 は、テキストファイルを使用して他のオプションを設定することもできます。 また、テーマカラーの「gtk」もお選びいただけます。

<!-- source:en p34 unit:189 -->

#### 6.4.3 デスクトップ環境適応計画 {#643-desktop-environment-adaptation-plan}

<!-- source:en p34 unit:190 -->

GNOMEの新バージョンであるGNOME 3は、GNOME 2.xと比較して大きな変化をもたらします。 GNOME 3は比較的直感的であり、左上隅にある「アクティビティ」をクリックするか、アプリケーション、ワークスペースのパーティションなどを表示するスワイプできます。 現在、Debian などの配布バージョンは、デフォルトデスクトップ環境として GNOME 3 を使用します。 KDE KDEは、Windowsのような「スタートメニュー」を豪華なインターフェイスで備えています。 OpenSUSE、PCLinuxOS、Mandrivaなどの多くの配布バージョンでは、KDEをデフォルトのデスクトップ環境として使用しています。

<!-- source:en p35 unit:191 -->

XFCE GNOME と KDE よりも少ないリソースを消費します。 軽量のデスクトップのために適した。 Windows インターフェイス環境と同様に。 LXDE LXDE は、主要なデスクトップ環境の4つで、リソースを消費する軽量なデスクトップです。

<!-- source:en p35 unit:192 -->

#### 6.4.4 クロム適応ソリューション {#644-chromium-adaptation-solution}

<!-- source:en p35 unit:193 -->

クロムブラウザは、H264、VP8、VP9、AV1などのさまざまなビデオフォーマットをサポートしています。 バージョン105以降、H265ビデオフォーマットのサポートを追加しました。 現在、Debian システムでは、Chromiumのビデオ ハードウェア解読のためのサポートが統合され、Chromium、V4L2のプラグイン、およびMPPの有効なハードウェア解読のカスタマイズされた版によって達成されました。 カスタマイズされたクロムの主な変更は次のとおりです。 クロムを修飾してv4l2 vdaサポートを有効にします。関連するパッチを追加する v4l2 mppプラグイン 欠点は次のとおりです。 解読はvp8、h264、h265、vp9、v1 bのみをサポートします。 プログラミングはvp8とh264 cのみに対応しています。 クロムのコンパイル(Yoctoによるコンプリートコンパイルプロセス)の変更が必要です。現在、YoctoやBuildrootなどのシステムをサポートするChromium Waylandパッチを提供しています。 一般的なプロセスは、ChromiumのV4L2 VDA/VEAを有効にし、ブート時に仮想v4l2ノードを作成し、仮想デバイス上のChromiumの操作は、v4l-rkmppプラグインにv4l-utilsを介した仮想デバイスで、mppインターフェイスへの呼び出しに変換します。

<!-- source:en p35 unit:194 -->

##### 6.4.4.1 バージョン {#6441-version}

<!-- source:en p35 unit:195 -->

```text
root@linaro-alip:~# chromium --version
Chromium 126.0.6478.126 stable
```

<!-- source:en p35 unit:196 -->

##### 6.4.4.2 テストする方法 {#6442-how-to-test}

<!-- source:en p35 unit:197 -->

下記のコマンドでテストを実行します。

<!-- source:en p35 unit:198 -->

```text
chromium --no-sandbox file:///usr/local/test.mp4
```

<!-- source:en p35 unit:199 -->

特定のテストスクリプトは /rockchip-test/chromium/test_chromium_with_video.sh にあります

<!-- source:en p36 unit:200 -->

```text
root@linaro-alip:~# /rockchip-test/chromium/test_chromium_with_video.sh
mpp[3048]: mpp_info: mpp version: 48962a10 author: Hongjin Li    2024-09-19
fix[avsd]: Fix attach dev error issue
[   73.431901] rk_vcodec: 27b00100.rkvdec:0 session 3129:1 time: 2893 us hw 2681
us
[   73.434160] rk_vcodec: 27b00100.rkvdec:0 session 3129:1 time: 2169 us hw 1935
us
[   73.437078] rk_vcodec: 27b00100.rkvdec:0 session 3129:1 time: 1500 us hw 1400
us
[   73.440013] rk_vcodec: 27b00100.rkvdec:0 session 3129:1 time: 1526 us hw 1497
us
[   73.441579] rk_vcodec: 27b00100.rkvdec:0 session 3129:1 time: 1345 us hw 1314
us
...
```

<!-- source:en p36 unit:201 -->

Linux4.19/5.10/6.1+ は、ハードウェアのデコードが次のコマンドで呼び出されるか確認できます。

<!-- source:en p36 unit:202 -->

```text
export mpp_syslog_perror=1
echo 0x100 > /sys/module/rk_vcodec/parameters/mpp_dev_debug
```

<!-- source:en p36 unit:203 -->

Linux4.4 は、以下のコマンドでハードウェアのデコードが呼び出されるかどうかを確認できます。

<!-- source:en p36 unit:204 -->

```text
export mpp_syslog_perror=1
echo 0x4 > /sys/module/rk_vcodec/parameters/debug
```

<!-- source:en p36 unit:205 -->

##### 6.4.4.3 デバッグ方法 {#6443-how-to-debug}

<!-- source:en p36 unit:206 -->

問題が発生した場合は、次のスイッチをオンにしてデバッグ用のログが増えます。

<!-- source:en p36 unit:207 -->

```text
export mpi_debug=1
export mpp_debug=1
export h264d_debug=1
```

<!-- source:en p36 unit:208 -->

ハードウェアアクセラレーションが使用されるかどうかを判断するために、実際にGPU利用率をチェックすることができます。

<!-- source:en p36 unit:209 -->

```text
cat /sys/devices/platform/*gpu/utilisation
```

<!-- source:en p36 unit:210 -->

加速やハードウェアのデコードが使用されていない場合は、GPU関連の問題、libv4l適応の問題、その他の許可関連の問題などの詳細な理由を分析する必要があります。 例えば、/etc/init.d/rockchip.sh に関連したデバイスノードを作成する

<!-- source:en p37 unit:211 -->

```text
/* Create dummy video node for chromium V4L2 VDA/VEA with rkmpp plugin */
echo dec > /dev/video-dec0
echo enc > /dev/video-enc0
chmod 660 /dev/video-*
chown root.video /dev/video-*

/* The chromium using fixed pathes for libv4l2.so */
ln -rsf /usr/lib/*/libv4l2.so /usr/lib/
[ -e /usr/lib/aarch64-linux-gnu/ ] && ln -Tsf lib /usr/lib64
```

<!-- source:en p37 unit:212 -->

また、関連するカーネルノードのパーミッションを /etc/udev/rules.d/99-rockchip-missions.rules で処理します。

<!-- source:en p37 unit:213 -->

```text
ACTION=="remove", GOTO="permissions_end"

/* VPU devices */
KERNEL=="avsd", MODE="0660", GROUP="video"
KERNEL=="vepu", MODE="0660", GROUP="video"
KERNEL=="h265e", MODE="0660", GROUP="video"
KERNEL=="rkvdec", MODE="0660", GROUP="video"
KERNEL=="rkvenc", MODE="0660", GROUP="video"
KERNEL=="mpp_service", MODE="0660", GROUP="video"
KERNEL=="vpu[_-]service", MODE="0660", GROUP="video"
KERNEL=="hevc[_-]service", MODE="0660", GROUP="video"

/* RGA device */
KERNEL=="rga", MODE="0660", GROUP="video"

/* MALI devices (/dev/mali for mali400) */
KERNEL=="mali*", MODE="0660", GROUP="video"
```

<!-- source:en p37 unit:214 -->

##### 6.4.4.4 性能試験 {#6444-performance-testing}

<!-- source:en p37 unit:215 -->

デフォルトでは、ディスプレイはGPUの加速モードを使用し、ビデオハードウェアデコードの一般的なプロセスは、ChromiumがV4L2 VDA/VEAを可能にすることです。 起動すると、仮想V4L2ノードが作成され、仮想デバイス上のChromiumの操作はv4l-utilsからv4l-rkmppプラグインにインターセプトされ、その後mppインターフェイスへの呼び出しに変換されます。 一般的なWebページテストブラウザには、次のものが含まれます。ARES-6 ARES-6は、最新のJavaScript機能の実行時間を測定し、素早く起動してスムーズに実行するブラウザが利点を持っています。 Basemark Web 3.0は、ブラウザの機能をWebアプリケーションを実行し、実際のクライアントのパフォーマンスを測定してブラウザのボトルネックを検出する包括的なWebブラウザのパフォーマンスベンチマークです。 ジェットストリーム2

<!-- source:en p38 unit:216 -->

JetStream 2は、最も先進的なWebアプリケーションに焦点を当てたJavaScriptとWebAssemblyのベンチマークスイートです。 素早く開始するブラウザ、コードを迅速に実行し、スムーズなスコアを上げる。 MotionMark 1.2 MotionMark は、ブラウザの複雑なシーンをターゲットフレームレートでアニメーションさせる機能を測定するグラフィックベンチマークです。 オクタンオクタンは、非推奨の初期の一般的なJavaScript性能ベンチマークです。 JSエンジンの性能を実際に測定できますが、現代のWebアプリケーション向けにJSエンジンの最適化を正確に反映しません。 Octane で作られた最適化は、現実的な Web ページに影響を及ぼすことが多いため、これらの最適化は現実世界のウェブサイトを遅くすることができます。 Speedometer 2.1 Speedometerは、Webアプリケーションの応答性を測定するブラウザベンチマークです。 デモウェブアプリケーションを使用して、ユーザーアクションをシミュレートしたり、To-do項目を追加したりできます。 オクタンと比較して、スピードメーターは、JSエンジンの最適化を正確に反映し、現代のWebアプリケーションに適しています。

<!-- source:en p38 unit:217 -->

##### 6.4.4.5 追加情報の取得 {#6445-additional-information-acquisition}

<!-- source:en p38 unit:218 -->

詳細は、URL の chrome://about を入力することができます。

<!-- source:en p38 unit:219 -->

```text
List of Chrome URLs
chrome://about
...
chrome://flags
chrome://gcm-internals
chrome://gpu
chrome://help
chrome://histograms
chrome://history
chrome://indexeddb-internals
chrome://inspect
chrome://interstitials
chrome://invalidations
chrome://settings
chrome://version
chrome://webrtc-internals
chrome://webrtc-logs
List of chrome://internals pages
chrome://internals/web-app

For Debug
The following pages are for debugging purposes only. Because they crash or hang
the renderer, they're not linked directly; you can type them into the address bar
if you need them.

chrome://badcastcrash/
chrome://memory-exhaust/
```

<!-- source:en p39 unit:220 -->

```text
chrome://memory-pressure-critical/
chrome://memory-pressure-moderate/
...
chrome://quit/
chrome://restart/
```

<!-- source:en p39 unit:221 -->

#### 6.4.5 Debian パンフロスト適応スキーム {#645-debian-panfrost-adaptation-scheme}

<!-- source:en p39 unit:222 -->

公式サイトの Debian Panfrost Adaptation をご覧ください。

<!-- source:en p39 unit:223 -->

### 6.5 Debianオーディオビデオ適応ソリューション {#65-debian-audio-video-adaptation-solution}

<!-- source:en p39 unit:224 -->

Rockchipプラットフォームの一般的なビデオエンコーディングとデコードプロセスの紹介

<!-- source:en p39 unit:225 -->

```text
vpu_service  -->  mpp --> GStreamer/rockit --> app
vpu_service: Driver
mpp: The video encoding and decoding middleware on the Rockchip platform, refer
to the mpp documentation for details
GStreamer/rockit: Interface with app and other components
```

<!-- source:en p39 unit:226 -->

現在、Debian システムでは、GStreamer は主にアプリとエンコーディング/デコードコンポーネントのインターフェイスに使用されます。 符号化および解読機能は、mpp が提供するテストインターフェイス(mpi_dec_test\mpi_enc_testなど)mppソースコード参照&lt;SDK&gt;/外部/mpp/テストデモ参照:&lt;SDK&gt;/外部/mpp/test 特定の SDKの文書を参照 Rockchip_Developer_Guide_MPP_CN.pdf

<!-- source:en p39 unit:227 -->

#### 6.5.1 可聴周波Pulseaudioのパスの適応 {#651-audio-pulseaudio-path-adaptation}

<!-- source:en p39 unit:228 -->

デフォルトでは、オーディオはパルスアウディオを使用し、通常は/etc/pulse/default.paの設定に十分です。 現在、ES8388 と RK809 のコーデックに対応したSDK対応をしています。

<!-- source:en p39 unit:229 -->

```text
+set-default-source alsa_input.platform-es8388-
sound.HiFi__hw_rockchipes8388__source
+set-default-sink alsa_output.platform-es8388-sound.HiFi__hw_rockchipes8388__sink
+set-default-source alsa_input.platform-rk809-
sound.HiFi__hw_rockchiprk809__source
+set-default-sink alsa_output.platform-rk809-sound.HiFi__hw_rockchiprk809__sink
```

<!-- source:en p39 unit:230 -->

より多くのコーデックのサポートを追加する必要がある場合は、次のコマンドで関連情報を入手してください。

<!-- source:en p39 unit:231 -->

```text
pactl list sinks short
pactl list sources short
```

<!-- source:en p40 unit:232 -->

詳細は、Debian公式のPulseAudioと&lt;SDK&gt;/docs/Common/AUDIO/Rockchip_Developer_Guide_PulseAudio_EN.pdfを参照してください。

<!-- source:en p40 unit:233 -->

#### 6.5.2 MPPおよびVPUの適応 {#652-mpp-and-vpu-adaptation}

<!-- source:en p40 unit:234 -->

デフォルトでは、MPPはデブにプレコンパイルされ、で統合されます

<!-- source:en p40 unit:235 -->

```text
/usr/lib/aarch64-linux-gnu/librockchip_mpp.so
/usr/lib/aarch64-linux-gnu/librockchip_mpp.so.0
/usr/lib/aarch64-linux-gnu/librockchip_mpp.so.1
```

<!-- source:en p40 unit:236 -->

また、カーネルが /dev/mpp_service 関連のノードを持っていることを確実にします。 特定の参照については、&lt;SDK&gt;/docs/Linux/Multimedia/Rockchip_Developer_Guide_MPP_EN.pdfを参照してください。

<!-- source:en p40 unit:237 -->

#### 6.5.3 GStreamerの適応 {#653-gstreamer-adaptation}

<!-- source:en p40 unit:238 -->

特定の参照については、&lt;SDK&gt;/docs/Linux/Multimedia/Rockchip_User_Guide_Linux_Gstreamer_EN.pdfを参照してください。

<!-- source:en p40 unit:239 -->

#### 6.5.4 ロケットの適応 {#654-rockit-adaptation}

<!-- source:en p40 unit:240 -->

&lt;SDK&gt;/docs/Linux/Multimedia/Rockchip_User_Guide_Linux_Rockit_EN.pdf を参照して下さい

<!-- source:en p40 unit:241 -->

### 6.6 Debianネットワーク適応ソリューション {#66-debian-network-adaptation-solution}

<!-- source:en p40 unit:242 -->

#### 6.6.1 RKWIFIBTの適応 {#661-rkwifibt-adaptation}

<!-- source:en p40 unit:243 -->

&lt;SDK&gt;/docs/Linux/Wifibt/Rockchip_Developer_Guide_Linux_WIFI_BT_EN.pdf を参照して下さい

<!-- source:en p40 unit:244 -->

### 6.7 Debian Webcam の適応ソリューション {#67-debian-webcam-adaptation-solution}

<!-- source:en p40 unit:245 -->

デフォルトのシステム Web カメラ アプリケーションは、GStreamer->mpp->vpu を呼び出すチーズで、Rockchip プラットフォーム上でのエンコーディングとデコードの実装を実現しています。 チーズを必要としない場合、GStreamerはUSBカメラを直接呼び出し、MIPI/CSIカメラ用のRockchipの3A効果に適応するためにも統合されています。 例えば、テストスクリプトは次のようになります。

<!-- source:en p40 unit:246 -->

```text
/rockchip-test$ tree -L 1 camera/
camera/
├── camera_rkaiq_test.sh
├── camera_rkisp_test.sh
├── camera_stresstest.sh
├── camera_test.sh
└── camera_usb_test.sh
```

<!-- source:en p41 unit:247 -->

#### 6.7.1 チーズの適応 {#671-cheese-adaptation}

<!-- source:en p41 unit:248 -->

チーズはDebianシステムで使用されるカメラアプリケーションで、実時間効果を適用したり、写真を撮ったり、動画を録画したりするなどの興味深い機能を提供しています。 チーズは、内蔵カメラやUSBカメラなど、ほぼすべての一般的なカメラをサポートしています。 チーズのいくつかの特徴は次のとおりです。 リアルタイム効果:チーズは、写真や録画ビデオを取るときにリアルタイムの効果を適用することができます。 これらは、黒と白、コミック、魚眼、油絵などを含む。 写真や録画ビデオを取る:チーズを使用すると、カメラを使用して写真や録画ビデオを撮影し、さまざまな異なる解像度とビデオフォーマットをサポートしています。 自動保存:チーズは、あなたが撮る写真と録画したビデオを自動的に保存することができます。 保存場所とファイル名を手動で選択することもできます。 ビデオプレビュー: チーズはリアルタイムのビデオプレビューを提供し、撮影前に効果をプレビューするのに便利です。 互換性: チーズは、内蔵カメラやUSBカメラなど、ほぼすべての一般的なカメラをサポートしています。 チーズアプリを適応させるためには、次の関連の問題が発生したと対処します。

<!-- source:en p41 unit:249 -->

##### 6.7.1.1 チーズ 有効なデバイスノードを取得できません {#6711-cheese-unable-to-acquire-valid-device-node}

<!-- source:en p41 unit:250 -->

チーズのデフォルトでは、動画に関連する名前の有効なデバイスを検索します。また、RockchipISPの実際のデバイス名情報は、以下の通りです(rkisp_mainpath、rkisp_selfpathなど)。

<!-- source:en p41 unit:251 -->

```text
root@rk3568:~# grep '' /sys/class/video4linux/video*/name
/sys/class/video4linux/video0/name:rkisp_mainpath
/sys/class/video4linux/video1/name:rkisp_selfpath
/sys/class/video4linux/video2/name:rkisp_rawwr0
/sys/class/video4linux/video3/name:rkisp_rawwr2
/sys/class/video4linux/video4/name:rkisp_rawwr3
/sys/class/video4linux/video5/name:rkisp_rawrd0_m
/sys/class/video4linux/video6/name:rkisp_rawrd2_s
/sys/class/video4linux/video7/name:rkisp-statistics
/sys/class/video4linux/video8/name:rkisp-input-param
```

<!-- source:en p41 unit:252 -->

GStreamer v4l2 プラグインをフィルタリングすることで解決しました。 /etc/profile.d/gst.sh に関連した環境変数を設定:

<!-- source:en p41 unit:253 -->

```text
# Default device for v4l2src
export GST_V4L2SRC_DEFAULT_DEVICE=/dev/video-camera0

# Available RK devices for v4l2src
export GST_V4L2SRC_RK_DEVICES=_mainpath_selfpath:_bypass:_scale
```

<!-- source:en p42 unit:254 -->

##### 6.7.1.2 チーズの高解像度カメラによるフレームロスの問題 {#6712-frame-loss-issue-with-high-resolution-camera-in-cheese}

<!-- source:en p42 unit:255 -->

チーズが imx415 を開くと、 mipi センサーはフレームロスを経験し、次の現象を展示します。

<!-- source:en p42 unit:256 -->

```text
root@linaro-alip:/# cheese -d rkisp_mainpath

[  488.510646] rkisp0-vir0: MIPI drop frame
[  488.544222] rkisp0-vir0: MIPI drop frame
[  488.577718] rkisp0-vir0: MIPI drop frame
[  488.611408] rkisp0-vir0: MIPI drop frame
[  488.644975] rkisp0-vir0: MIPI drop frame
[  488.678581] rkisp0-vir0: MIPI drop frame

Output     rkisp_mainpath Format:UYVY Size:4672x3504
```

<!-- source:en p42 unit:257 -->

デバイスから得られるサイズは、当社のハードウェアがサポートする範囲を超える4672x3504です。 現在、ISPのmpの最大出力はGstreamer v4l2プラグインで3840x2160に限定されています。 /etc/profile.d/gst.sh に関連した環境変数を設定:

<!-- source:en p42 unit:258 -->

```text
# Max resolution for v4l2src
export GST_V4L2SRC_MAX_RESOLUTION=3840x2160
```

<!-- source:en p42 unit:259 -->

##### 6.7.1.3 チーズ獲得の例外をフォーマットする {#6713-format-exceptions-in-cheese-acquisition}

<!-- source:en p42 unit:260 -->

カーネルISPドライバは特定のフォーマットのサポートを報告しているが、たとえば、ISPドライバではサポートされていない形式もあります。 たとえば:

<!-- source:en p42 unit:261 -->

```text
root@linaro-alip:~# v4l2-ctl --list-formats-ext -d /dev/video8
ioctl: VIDIOC_ENUM_FMT
        Type: Video Capture Multiplanar

        [0]: 'UYVY' (UYVY 4:2:2)
                Size: Stepwise 32x16 - 4672x3504 with step 8/8
        [1]: '422P' (Planar YUV 4:2:2)
                Size: Stepwise 32x16 - 4672x3504 with step 8/8
        [2]: 'NV16' (Y/CbCr 4:2:2)
                Size: Stepwise 32x16 - 4672x3504 with step 8/8
...
```

<!-- source:en p42 unit:262 -->

現在、NV12やNV16などのフォーマットがテストされ、正常であることが判明していますが、I420フォーマットは内容異常表示を行い、未対応のフォーマットが多々あります。 初期のWindowsアプリケーションは、RGBフォーマットを優先することが多いため、ISPドライバがRGBフォーマットのサポートを報告した場合に、実際には機能しないと、多くのアプリケーションが誤動作を引き起こします。

<!-- source:en p43 unit:263 -->

ソリューション: 現在、Gstreamer v4l2 環境変数で優先するフォーマットが選択されています。 /etc/profile.d/gst.sh に関連した環境変数を設定:

<!-- source:en p43 unit:264 -->

```text
# Preferred formats for videoconvert
export GST_VIDEO_CONVERT_PREFERRED_FORMAT=NV12:NV16:I420:YUY2
```

<!-- source:en p43 unit:265 -->

##### 6.7.1.4 チーズ録音フリーズ問題 {#6714-cheese-recording-freeze-issue}

<!-- source:en p43 unit:266 -->

チーズでは、ハードコードされたソフトウェアvp8encが使用されますが、ネイティブのパルスオーディオは機能障害や凍結を引き起こす可能性があります。 ソリューション:現在、GStreamerとPulseaudioを通じてソフトウェアvp8encエンコーディングのサポートが更新されます。 /etc/profile.d/gst.sh に関連した環境変数を設定:

<!-- source:en p43 unit:267 -->

```text
export GST_MPP_VP8ENC_FAKE_VP8ENC=1
```

<!-- source:en p43 unit:268 -->

##### 6.7.1.5 チーズビデオ録画エンコーディング用mppを使用 {#6715-using-mpp-for-cheese-video-recording-encoding}

<!-- source:en p43 unit:269 -->

チーズのデフォルトでは、vvp8encソフトウェアエンコーダを使用して、パフォーマンスが低下します。 デフォルト変更は、次のようにします。Rockchipmppのmppvp8encハードウェアエンコーディングの使用を強制します。

<!-- source:en p43 unit:270 -->

```text
--- a/libcheese/cheese-camera.c
+++ b/libcheese/cheese-camera.c
@@ -442,7 +442,7 @@ cheese_camera_set_video_recording (CheeseCamera *camera,
GError **error)
   gboolean res;
   /* Check if we can use global preset for vp8enc. */
-  video_enc = gst_element_factory_make ("vp8enc", "vp8enc");
+  video_enc = gst_element_factory_make ("mppvp8enc", "vp8enc");
   video_preset = (gchar *) &CHEESE_VIDEO_ENC_PRESET;
   res = gst_preset_load_preset (GST_PRESET (video_enc), video_preset);
```

<!-- source:en p43 unit:271 -->

このように確認することができます。

<!-- source:en p43 unit:272 -->

```text
root@linaro-alip:/# gst-inspect-1.0 |grep vp8
vpx:  vp8dec: On2 VP8 Decoder
vpx:  vp8enc: On2 VP8 Encoder
rtp:  rtpvp8depay: RTP VP8 depayloader
rtp:  rtpvp8pay: RTP VP8 payloader
rockchipmpp:  mppvp8enc: Rockchip Mpp VP8 Encoder
```

<!-- source:en p43 unit:273 -->

以下は、Rockchipのエンコーディングサポートステータスです。 機能の指定テーブルを符号化する

<!-- source:en p44 unit:274 -->

| 破片の名前 | H264 | H265 | VP8 |
| --- | --- | --- | --- |
| RK3588 | 7680x4320@30f | 7680x4320@30f | 1920x1088@30f |
| RK3566/RK3568 | 1920x1088@60f | 1920x1088@60f | N/A |
| RK3562 | 1920x1088@60f | N/A | N/A |
| RK3399 | 1920x1088@30f | N/A | 1920x1088@30f |
| RK3328 | 1920x1088@30f | 1920x1088@30f | 1920x1088@30f |
| RK3288 | 1920x1088@30f | N/A | 1920x1088@30f |
| RK3326 | 1920x1088@30f | N/A | 1920x1088@30f |
| PX30 | 1920x1088@30f | N/A | 1920x1088@30f |
| RK312X | 1920x1088@30f | N/A | 1920x1088@30f |

<!-- source:en p44 unit:275 -->

##### 6.7.1.6 チーズイメージと動画のストレージパスを変更する方法 {#6716-how-to-change-the-storage-path-for-cheese-images-and-videos}

<!-- source:en p44 unit:276 -->

デフォルトは、画像や動画の保存パスがディレクトリー~/.gnome2/cheese にあります。 パスを変更する必要がある場合は、次の手順に従って変更します。

<!-- source:en p44 unit:277 -->

```text
cat << EOF >~/.config/user-dirs.dirs
> #!/bin/bash
> XDG_DESKTOP_DIR="$HOME/Desktop"
> XDG_DOWNLOAD_DIR="$HOME/Downloads"
> XDG_TEMPLATES_DIR="$HOME/Templates"
> XDG_PUBLICSHARE_DIR="$HOME/Public"
> XDG_DOCUMENTS_DIR="$HOME/Documents"
> XDG_MUSIC_DIR="$HOME/Music"
> XDG_PICTURES_DIR="$HOME/Pictures"
> XDG_VIDEOS_DIR="$HOME/Videos"
> EOF
```

<!-- source:en p44 unit:278 -->

XDG_VIDEOS_DIRがビデオパスで、XDG_PICTURES_DIRはイメージパスです。

<!-- source:en p44 unit:279 -->

#### 6.7.2 RKISPの適応 {#672-rkisp-adaptation}

<!-- source:en p44 unit:280 -->

支援サービス ISP1 .Xはチップ等に主に適当 RK3399/RK3288/PX30/RK3326

<!-- source:en p44 unit:281 -->

```text
rkisp/
└── camera_engine_rkisp-v2.2.0_arm64.deb
```

<!-- source:en p45 unit:282 -->

#### 6.7.3 RKAIQの適応 {#673-rkaiq-adaptation}

<!-- source:en p45 unit:283 -->

RK3566/RK3568/RK3588/RK3562および他の破片に主に適当ISP21/30/32-Liteの異なった版を、支えて下さい

<!-- source:en p45 unit:284 -->

```text
rkaiq/
├── camera_engine_rkaiq_rk3562_arm64.deb
├── camera_engine_rkaiq_rk3568_arm64.deb
└── camera_engine_rkaiq_rk3588_arm64.deb
```

<!-- source:en p45 unit:285 -->

##### 6.7.3.1 RKAIQのデバッグ {#6731-rkaiq-debugging}

<!-- source:en p45 unit:286 -->

rkaiqバージョンと関連するログを確認します

<!-- source:en p45 unit:287 -->

```text
root@linaro-alip:/# cat /var/log/syslog |grep rkaiq
...
Jun 18 17:37:50 linaro-alip rkaiq: ************************** VERSION INFOS
**************************
Jun 18 17:37:50 linaro-alip rkaiq: version release date: 2023-10-07
Jun 18 17:37:50 linaro-alip rkaiq:          AIQ:       AIQ v5.0x4.0
Jun 18 17:37:50 linaro-alip rkaiq:    IQ PARSER:       Calib
v1.4.8,magicCode:1170944
Jun 18 17:37:50 linaro-alip rkaiq: ************************ VERSION INFOS END
************************
```

<!-- source:en p45 unit:288 -->

rkaiqサービスがroot@linaro-alipを実行しているかどうかを確認してください:/#ps aux &#124;grep rkaiqルート2339 0.0 0.4 163020 8076 ? Sl 17:37 0:00 /usr/bin/rkaiq_3A_serverの根2340 0.0 0.0 8508 1240? S 17:37 0:00 ロガー -t rkaiq ルート 2699 0.0 6264 604 ttyFIQ0 S+ 17:42 0:00 grep rkaiq カーネル ISP デバッグ ログ echo 3 > /sys/module/video_rkisp/parameters/debug echo 3 > / sys/module/ video_rkcif/meterspara/debug rkaiq デバッグ ログ AE モジュール: echo モジュール: echo モジュール 0x1ff4 > /tmp/.rkaiq_log AWBモジュール ログ: echo 0x2ff4 > /tMP/.rkaiq_log AFモジュール ログ: eCHO 0x4ff4 > /tエムプ/.rkaiq_log HDRモジュール ログ: e-cho 0x20ff3 > /tmp/ .rkaiq_log NRモジュール ログ: エコー 0x40ff4 > /tmp/.rkaiq_log

```text
root@linaro-alip:/# ps aux |grep rkaiq
root 2339 0.0 0.4 163020 8076 ? Sl 17:37 0:00 /usr/bin/rkaiq_3A_server
root 2340 0.0 0.0 8508 1240 ? S 17:37 0:00 logger -t rkaiq
root 2699 0.0 0.0 6264 604 ttyFIQ0 S+ 17:42 0:00 grep rkaiq
echo 3 > /sys/module/video_rkisp/parameters/debug
echo 3 > /sys/module/video_rkcif/parameters/debug
# AE
echo 0x1ff4 > /tmp/.rkaiq_log
# AWB
echo 0x2ff4 > /tmp/.rkaiq_log
# AF
echo 0x4ff4 > /tmp/.rkaiq_log
# HDR
echo 0x20ff3 > /tmp/.rkaiq_log
# NR
echo 0x40ff4 > /tmp/.rkaiq_log
```

<!-- source:en p46 unit:289 -->

絞りログ: エコー 0x2000ff3 > /tmp/.rkaiq_log シャープログ: エコー 0x80000ff4 > /tmp/.rkaiq_log CAMHW ログ: echo 0x4000000ff4 > /tmp/.rkaiq_log チェックデバイスノード情報

```text
# Dehaze
echo 0x2000ff3 > /tmp/.rkaiq_log
# Sharp
echo 0x80000ff4 > /tmp/.rkaiq_log
# CAMHW
echo 0x4000000ff4 > /tmp/.rkaiq_log
```

<!-- source:en p46 unit:290 -->

```text
root@linaro-alip:/# grep '' /sys/class/video4linux/video*/name
/sys/class/video4linux/video0/name:stream_cif_mipi_id0
/sys/class/video4linux/video1/name:stream_cif_mipi_id1
/sys/class/video4linux/video2/name:stream_cif_mipi_id2
/sys/class/video4linux/video3/name:stream_cif_mipi_id3
/sys/class/video4linux/video4/name:rkcif_scale_ch0
/sys/class/video4linux/video5/name:rkcif_scale_ch1
/sys/class/video4linux/video6/name:rkcif_scale_ch2
/sys/class/video4linux/video7/name:rkcif_scale_ch3
/sys/class/video4linux/video8/name:rkcif_tools_id0
/sys/class/video4linux/video9/name:rkcif_tools_id1
/sys/class/video4linux/video10/name:rkcif_tools_id2
...
```

<!-- source:en p46 unit:291 -->

### 6.8 Debianの電力管理適応ソリューション {#68-debian-power-management-adaptation-solution}

<!-- source:en p46 unit:292 -->

#### 6.8.1 電力管理の適応 {#681-power-management-adaptation}

<!-- source:en p46 unit:293 -->

Debian の電源管理は非常に複雑で、例えば複数のスタンバイパスを持つ異なるシステムがいくつかあります。power-key.sh ボタンはスタンバイ (pm-utils または直接ノードを書く)、午後-utils コマンドスタンバイ (hook script を実行した後にノードを書く) を追加しました。 xfce4、mate、gnomeなどのデスクトップシステムの自動スタンバイは、一般的にシステム化された、コンソールキットまたはPM-utilsシステムで先行しています(直接ノードを書く)。 ここでは、システム化されたデフォルトを強制的に優先して、待機とウェイクアッププロセスを実行するために、システム化を試みます。 Debian のオーバーレイ/etc/Powermanager は、デフォルトで関連した設定ファイルを統合しました。

<!-- source:en p46 unit:294 -->

```text
├── 01npu
├── 02npu
├── 03wifibt
├── 04wifibt
├── power-key.conf
├── power-key.sh
├── triggerhappy
└── triggerhappy.service
```

<!-- source:en p46 unit:295 -->

etc/init.d/rockchip.shは、電力管理の特別な処理がいくつかあることを確認することができます。 特にNPUやRKWIFIBT部品、パワーボタン加工も行えます。

<!-- source:en p46 unit:296 -->

```text
# support power management
```

<!-- source:en p47 unit:297 -->

```text
if [ -e "/usr/sbin/pm-suspend" -a -e /etc/Powermanager ] ;
then
    mv /etc/Powermanager/power-key.sh /usr/bin/
    mv /etc/Powermanager/power-key.conf /etc/triggerhappy/triggers.d/
    if [[ "$CHIPNAME" == "rk3399pro" ]];
    then
        mv /etc/Powermanager/01npu /usr/lib/pm-utils/sleep.d/
        mv /etc/Powermanager/02npu /lib/systemd/system-sleep/
    fi
    mv /etc/Powermanager/03wifibt /usr/lib/pm-utils/sleep.d/
    mv /etc/Powermanager/04wifibt /lib/systemd/system-sleep/
    mv /etc/Powermanager/triggerhappy /etc/init.d/triggerhappy

    rm /etc/Powermanager -rf
    service triggerhappy restart
fi
```

<!-- source:en p47 unit:298 -->

ウェイクアップ処理が必要な他の特別なモジュールがある場合、次の2つの構成ディレクトリに配置できます。

<!-- source:en p47 unit:299 -->

```text
/usr/lib/pm-utils/sleep.d/ and  /lib/systemd/system-sleep/
```

<!-- source:en p47 unit:300 -->

スタンバイテストやウェイクアップテストについては、/rockchip-test/suspend_resume/suspend_resume.sh を参照してください。 他のチップに関連した睡眠およびウェイクアップの具体的な処理については、開発文書&lt;SDK&gt;/docs/en/Common/TRUST/Rockchip_RK3588_Developer_Guide_System_Suspend_EN.pdfを参照することができます。

<!-- source:en p47 unit:301 -->

#### 6.8.2 パワーマネジメント構成 {#682-power-management-configuration}

<!-- source:en p47 unit:302 -->

主に、DPMS とスリープスタンバイ関連の設定を中心に xfce4 の電力管理構成について議論しています。 特定の構成は次の通り記述されます:

<!-- source:en p47 unit:303 -->

```text
#/etc/xdg/xfce4/xfconf/xfce-perchannel-xml/xfce4-power-manager.xml

<channel name="xfce4-power-manager" version="1.0">
  <property name="xfce4-power-manager" type="empty">
    <!-- Let other power manager(e.g. trigger-happy) handle power key -->
    <property name="power-button-action" type="uint" value="0"/>

    <!-- Disable DPMS(auto screen-off) by default -->
    <property name="dpms-enabled" type="bool" value="false"/>
    <property name="blank-on-ac" type="int" value="0"/>

    <!-- Disable Screen lock by default -->
    <property name="lock-screen-suspend-hibernate" type="bool" value="false"/>
  </property>
</channel>
```

<!-- source:en p48 unit:304 -->

### 6.9 Debian AI 適応計画 {#69-debian-ai-adaptation-plan}

<!-- source:en p48 unit:305 -->

Rockchipプラットフォーム NPU 関連の適応、RKNPU は主にモデル変換、モデルの推論、モデル性能評価機能などに使用される。

<!-- source:en p48 unit:306 -->

#### 6.9.1 RKNPUの適応 {#691-rknpu-adaptation}

<!-- source:en p48 unit:307 -->

主にRK3568/RK3566/RK3588のような破片のために使用される

<!-- source:en p48 unit:308 -->

```text
rknpu2/
└── rknpu2.tar
```

<!-- source:en p48 unit:309 -->

#### 6.9.2 RKNNのテスト {#692-rknn-testing}

<!-- source:en p48 unit:310 -->

主にNPU周波数スケーリング/ストレス/デモ関連テストが含まれています

<!-- source:en p48 unit:311 -->

```text
/rockchip-test/npu2/
├── npu_freq_scaling.sh
├── npu_stress_test.sh
├── npu_test.sh
├── rknn_demo.sh
└── rknn_stress_test
```

<!-- source:en p48 unit:312 -->

### 6.10 Debianファームウェアのアップグレードソリューション {#610-debian-firmware-upgrade-solution}

<!-- source:en p48 unit:313 -->

Debianファームウェアのアップグレード方法は、主に次のようにします。 USBアップグレードSDカードまたはUSBフラッシュドライブブートアップグレードバーナーは、OTAアップグレードは、Recoveryアップグレード(Loader、パラメータ、その他のパーティション、顧客定義されたパーティションを含む)、A / Bパーティションアップグレード、および差分アップグレードに分割されます。 詳細は、&lt;SDK&gt;/docs/en/Linux/Recovery/Rockchip_Developer_Guide_Linux_Upgrade_EN.pdfを参照してください。

<!-- source:en p49 unit:314 -->

### 6.11 Debian セキュアブートソリューション {#611-debian-secure-boot-solution}

<!-- source:en p49 unit:315 -->

#### 6.11.1 セキュアブート {#6111-secure-boot}

<!-- source:en p49 unit:316 -->

Secure Boot は、主に AVB と FIT メソッドに分けられ、各チップに対する次のサポートを行います。

<!-- source:en p49 unit:317 -->

| 破片の名前 | カーネル検証方法 | カーネルのバージョン | ストレージ媒体 |
| --- | --- | --- | --- |
| RK3399/RK3288 | AVB | 4.4 | eFuse |
| RK3308/RK3328/RK3326/PX30/RK3358 | AVB | 4.4 | OTP |
| RK3588/RK3562/RK3566/RK3568 | FIT | 5.10 | OTP |

<!-- source:en p49 unit:318 -->

詳細は、&lt;SDK&gt;/docs/en/Linux/Security/Rockchip_Developer_Guide_Linux_Secure_Boot_EN.pdfを参照してください。

<!-- source:en p49 unit:319 -->

### 6.12 Debian の接触適応の解決 {#612-debian-touch-adaptation-solution}

<!-- source:en p49 unit:320 -->

X サーバー構成は、maxrix 関連のパラメーターやコマンドラインでテストを設定し、設定する必要があります。

<!-- source:en p49 unit:321 -->

### 6.13 Debian USB デバイス適応ソリューション {#613-debian-usb-device-adaptation-solution}

<!-- source:en p49 unit:322 -->

現在、usbdeviceに関連するサービスのサポートは、usb adb/acm/hid/mtp/rndis/uac1/uac2/ums/uvcなどのサポート機能に追加されています。 システムサービスは/lib/systemd/system/usbdevice.serviceにあります。 USB 関連の機能は、/etc/profile.d/usbdevice.sh を通して、例えば構成することができます:

<!-- source:en p49 unit:323 -->

```text
#!/bin/sh

# The env variables below can be overridden

# option: adb acm hid mtp ntb rndis uac1 uac2 ums uvc
export USB_FUNCS="adb"

export UMS_FILE=/userdata/ums_shared.img
export UMS_SIZE=256M
export UMS_FSTYPE=vfat
export UMS_MOUNT=0
export UMS_MOUNTPOINT=/mnt/ums
export UMS_RO=0
```

<!-- source:en p50 unit:324 -->

ログをデバッグするのは /tmp/usbdevice.log にあり、サポートされている USB 関数は、設定ファイル /tmp/.usbdevice でチェックできます。

<!-- source:en p50 unit:325 -->

### 6.14 Debianセンサーの適応ソリューション {#614-debian-sensor-adaptation-solution}

<!-- source:en p50 unit:326 -->

ステナー/lsensor... lm-sensorsパッケージをインストール

<!-- source:en p50 unit:327 -->

```text
sudo apt-get install lm-sensors
```

<!-- source:en p50 unit:328 -->

センサーをシステムに検知

<!-- source:en p50 unit:329 -->

```text
sudo sensors-detect
```

<!-- source:en p50 unit:330 -->

センサーのスキャンや、各センサーのサポートを有効にするためのプロンプトが表示されます。 使用するセンサーのサポートを有効にするために、プロンプトに従ってください。 インストールをテストする

<!-- source:en p50 unit:331 -->

```text
sensors
```

<!-- source:en p50 unit:332 -->

### 6.15 Debian システム情報 {#615-debian-system-information}

<!-- source:en p50 unit:333 -->

#### 6.15.1 特定の Debian 版数 {#6151-specific-debian-version-number}

<!-- source:en p50 unit:334 -->

```text
root@linaro-alip:~# cat /etc/debian_version
11.8
```

<!-- source:en p50 unit:335 -->

#### 6.15.2 Debian バージョン情報 {#6152-debian-version-information}

<!-- source:en p50 unit:336 -->

```text
root@linaro-alip:~# cat /etc/os-release
PRETTY_NAME="Debian GNU/Linux 11 (bullseye)"
NAME="Debian GNU/Linux"
VERSION_ID="11"
VERSION="11 (bullseye)"
VERSION_CODENAME=bullseye
ID=debian
HOME_URL="https://www.debian.org/"
SUPPORT_URL="https://www.debian.org/support"
BUG_REPORT_URL="https://bugs.debian.org/"
BUILD_INFO="root@pc April 27, 2022 Wednesday 11:49:33 CST"
```

<!-- source:en p51 unit:337 -->

#### 6.15.3 Debianシステムハードウェア情報 {#6153-hardware-information-of-debian-system}

<!-- source:en p51 unit:338 -->

```text
root@linaro-alip:~# hardinfo  -r
Computer
 Summary
 Operating System
 Kernel Modules
 Boots
 Languages
 Filesystems
 Display
 Environment Variables
 Development
 Users
 Groups
...
```

<!-- source:en p51 unit:339 -->

#### 6.15.4 Debian システムログ情報 {#6154-debian-system-log-information}

<!-- source:en p51 unit:340 -->

```text
/info/
├── clk_summary -> /sys/kernel/debug/clk/clk_summary
├── cmdline -> /proc/cmdline
├── cpuinfo -> /proc/cpuinfo
├── device-tree -> /proc/device-tree
├── diskstats -> /proc/diskstats
├── dma_buf -> /sys/kernel/debug/dma_buf
├── dri -> /sys/kernel/debug/dri
├── fstab -> /etc/fstab
├── gpio -> /sys/kernel/debug/gpio
├── interrupts -> /proc/interrupts
├── iomem -> /proc/iomem
├── kallsyms -> /proc/kallsyms
├── log -> /var/log
├── meminfo -> /proc/meminfo
├── mountall.log -> /tmp/mountall.log
├── os-release -> /etc/os-release
├── partitions -> /proc/partitions
├── pinctrl -> /sys/kernel/debug/pinctrl/
├── rkcif-mipi-lvds -> /proc/rkcif-mipi-lvds
├── rk_dmabuf -> /proc/rk_dmabuf
├── rkisp0-vir0 -> /proc/rkisp0-vir0
├── slabinfo -> /proc/slabinfo
├── softirqs -> /proc/softirqs
├── version -> /proc/version
└── wakeup_sources -> /sys/kernel/debug/wakeup_sources

...
```

<!-- source:en p52 unit:341 -->

### 6.16 Debian のトリミング {#616-debian-trimming}

<!-- source:en p52 unit:342 -->

Debian の配布は、各バージョンの新しい機能の追加により、ディスク容量がますますます増える必要があります。 ここでは、Rockchipアームプラットフォームのデスクトップ版のトリミングを一部行っております。 ファームウェアをトリミングするには、次のように:ベースファームウェアパッケージ

<!-- source:en p52 unit:343 -->

```text
debian/ubuntu-build-service/bullseye-desktop-arm64/customization/package-
lists/linaro.list.chroot
```

<!-- source:en p52 unit:344 -->

ロックチップシェルスクリプトにパッケージを追加

<!-- source:en p52 unit:345 -->

```text
mk-rootfs-buster.sh
```

<!-- source:en p52 unit:346 -->

また、以下のファームウェアから削除できます。mesa libgl1-mesa-dri パッケージは、 /usr/lib/*/dri/ では、kms_swrast_dri.so と swrast_dri.so のみを保持します。 linux-firmwareパッケージ(現時点で)、 /usr/lib/firmware は、使用するファームウェアのみを保持します(一般的にはそれを必要としません)。パッケージは、x11 のマリパッケージのみがチップに対応するものです。 var/cache さらに、画像を作成する際は、mk-image.sh 内の dd イメージファイルのサイズを調整することもできます。

<!-- source:en p52 unit:347 -->

```text
truncate -s 2500M rootfs.img
mkfs.ext4 -d binary rootfs.img
```

<!-- source:en p52 unit:348 -->

主なシステム空間利用は以下のとおりです。

<!-- source:en p52 unit:349 -->

```text
root@pc:/# du -sh */
120M    bin/
22M boot/
12K dev/
10M etc/
20K home/
1.6G    lib/
4.0K    media/
4.0K    mnt/
4.0K    opt/
4.0K    proc/
36M rockchip-test/
28K root/
44K run/
26M sbin/
4.0K    srv/
4.0K    sys/
18M system/
```

<!-- source:en p53 unit:350 -->

```text
4.0K    tmp/
1.3G    usr/
73M var/
8.0K    vendor/
```

<!-- source:en p53 unit:351 -->

インストールしたパッケージがシステムに設置されているスペースを次の方法で表示することもできます。

<!-- source:en p53 unit:352 -->

```text
dpkg-query -Wf '${Installed-size}K\t${Package}\t${Status}\n' | grep -w installed
| column -t|sort -h
```

<!-- source:en p53 unit:353 -->

### 6.17 Debianのテスト {#617-debian-testing}

<!-- source:en p53 unit:354 -->

Rockchipストレステストスクリプトの統合 rockchip_test は、機能性、ストレス、パフォーマンス関連のテストを統合します。

<!-- source:en p53 unit:355 -->

```text
root@linaro-alip:~# /rockchip-test/rockchip_test.sh

cpu test:             1 (cpufreq stresstest)
ddr test:             2 (memtester & stressapptest)
gpu test:             3 (use glmark2)
npu test:             4 (npu2:rk3588)
auto reboot test:     5 (reboot tests)
suspend_resume test:  6 (suspend & resume)
nand power lost test: 7 (S5 stress tests)
flash stress test:    8 (flash tests)
audio test:           9 (audio tests)
recovery test:        10 (default wipe all)
bluetooth test:       11 (bluetooth on&off test)
wifi test:            12 (wifi on&off test)
ethernet test:        13 (ethernet tests)
camera test:          14 (use rkaiq_demo)
video test:           15 (use gstreamer-wayland and app_demo)
chromium test:        16 (chromium with video hardware acceleration)
hardware information:  17 (to get the hardware information)

*****************************************************
please input your test module:
```

<!-- source:en p53 unit:356 -->

### 6.18 Debian 用のデバッグツール {#618-debugging-tools-for-debian}

<!-- source:en p53 unit:357 -->

#### 6.18.1 ADBツール {#6181-adb-tools}

<!-- source:en p53 unit:358 -->

##### 6.18.1.1 ADBの概要 {#61811-overview-of-adb}

<!-- source:en p53 unit:359 -->

デバイスのシェル(コマンド・ライン)を実行し、エミュレータやデバイス用のポートマッピングを管理します。 アップロード/コンピューターとデバイス間でファイルをダウンロード

<!-- source:en p54 unit:360 -->

Debian デバイス ADB にローカル ソフトウェアをインストールするには、クライアントが主に PC を参照する「クライアント サーバー」プログラムで、サーバーは Debian デバイスの物理マシンまたは仮想マシンです。 PCがDebianデバイスに接続する方法に応じて、ADBはネットワークADBの2つのカテゴリに分けることができます。ホストは有線/無線ネットワーク(同じローカルエリアネットワーク)を介してSTBデバイスに接続します。 USB ADB:ホストはUSBケーブルを介してSTBデバイスに接続します

<!-- source:en p54 unit:361 -->

##### 6.18.1.2 USB ADB の使用指示 {#61812-usb-adb-usage-instructions}

<!-- source:en p54 unit:362 -->

USB ADBの使用制限:USB OTGポートのみが複数のクライアントをサポートしていません。ホスト接続を1つのデバイスに同時にサポートするだけでなく、複数のデバイス接続の手順への接続をサポートしていません。接続が成功している場合は、「アドブデバイス」コマンドを実行します。 マシンのシリアル番号が表示された場合、成功した接続を示します。

<!-- source:en p54 unit:363 -->

#### 6.18.2 システム分析によるブートパフォーマンスの分析 {#6182-analyzing-boot-performance-with-systemd-analyze}

<!-- source:en p54 unit:364 -->

systemd-analyzeは起動時にサービスによって消費される時間を分析するのに使用されるブートの性能を分析するためのツールです。 各初期化ステップで消費した時間を表示します

<!-- source:en p54 unit:365 -->

```text
root@linaro-alip:/# systemd-analyze time
Startup finished in 1.523s (kernel) + 3.833s (userspace) = 5.357s
graphical.target reached after 3.810s in userspace
```

<!-- source:en p54 unit:366 -->

全ユニットの初期化時刻を一覧表示

<!-- source:en p54 unit:367 -->

```text
root@linaro-alip:/# systemd-analyze blame

1.680s rkwifibt.service
1.368s keyboard-setup.service
1.148s console-setup.service
 588ms blueman-mechanism.service
 557ms dev-mmcblk0p6.device
 495ms usbdevice.service
 319ms udisks2.service
 287ms resize-all.service
 283ms systemd-udev-trigger.service
 246ms systemd-journal-flush.service
 203ms user@0.service
 198ms user@1000.service
 196ms NetworkManager.service
 185ms nginx.service
 185ms systemd-rfkill.service
```

<!-- source:en p55 unit:368 -->

```text
184ms systemd-journald.service
...
```

<!-- source:en p55 unit:369 -->

#### 6.18.3 性能調整ツール {#6183-performance-tuning-tool}

<!-- source:en p55 unit:370 -->

性能調整ツールのパーフ、使用導入は次のとおりです。

<!-- source:en p55 unit:371 -->

```text
apt install -fy linux-perf-5.10

root@linaro-alip:/# perf

 usage: perf [--version] [--help] [OPTIONS] COMMAND [ARGS]

 The most commonly used perf commands are:
   annotate        Read perf.data (created by perf record) and display annotated
code
   archive         Create archive with object files with build-ids found in
perf.data file
   bench           General framework for benchmark suites
   buildid-cache   Manage build-id cache.
   buildid-list    List the buildids in a perf.data file
   c2c             Shared Data C2C/HITM Analyzer.
   config          Get and set variables in a configuration file.
   data            Data file related processing
   diff            Read perf.data files and display the differential profile
   evlist          List the event names in a perf.data file
   ftrace          simple wrapper for kernel's ftrace functionality
   inject          Filter to augment the events stream with additional
information
   kallsyms        Searches running kernel for symbols
   kmem            Tool to trace/measure kernel memory properties
   kvm             Tool to trace/measure kvm guest os
   list            List all symbolic event types
   lock            Analyze lock events
   mem             Profile memory accesses
   record          Run a command and record its profile into perf.data
   report          Read perf.data (created by perf record) and display the
profile
   sched           Tool to trace/measure scheduler properties (latencies)
   script          Read perf.data (created by perf record) and display trace
output
   stat            Run a command and gather performance counter statistics
   test            Runs sanity tests.
   timechart       Tool to visualize total system behavior during a workload
   top             System profiling tool.
   version         display the version of perf binary
   probe           Define new dynamic tracepoints
   trace           strace inspired tool
```

<!-- source:en p56 unit:372 -->

## 7. . Debian セキュリティ アップデート {#7-debian-security-updates}

<!-- source:en p56 unit:373 -->

Debian Security Updates は、Debian-security のリファレンスを以下のように更新します。また、APT を使用して最新のセキュリティ更新を便利に取得できます。 Debian のオペレーティングシステムが最新のセキュリティ更新を受信できるようにするには、次の行を /etc/apt/sources.list ファイルに追加してください。

<!-- source:en p56 unit:374 -->

```text
deb http://security.debian.org/debian-security bookworm-security main contrib
non-free non-free-firmware
```

<!-- source:en p56 unit:375 -->

変更を保存した後、以下の2つのコマンドを実行して、セキュリティの更新をダウンロードしインストールしてください。

<!-- source:en p56 unit:376 -->

```text
apt-get update && apt-get upgrade
```

<!-- source:en p56 unit:377 -->

パッケージや他のパッケージでセキュリティの問題を見つけた場合は、Eメールアドレスチーム@security.debian.org までお問い合わせください。 既存のセキュリティ問題を追跡し、メンテナーがセキュリティの問題の解決や修正を支援したり、セキュリティアドバイザリーの送信やセキュリティ管理の責任者を務める。debian.org 最新アラート 次のページは、デビアセキュリティ・お知らせメーリングリストに掲載されたセキュリティアラートの簡単なアーカイブです。

<!-- source:en p56 unit:378 -->

```text
[2023/08/07] DSA-5471-1 libhtmlcleaner-java security update
[2023/08/06] DSA-5470-1 python-werkzeug security update
[2023/08/05] DSA-5469-1 thunderbird security update
[2023/08/05] DSA-5468-1 webkit2gtk security update
[2023/08/04] DSA-5467-1 chromium security update
[2023/08/04] DSA-5466-1 ntpsec security update
[2023/08/03] DSA-5465-1 python-django security update
[2023/08/03] DSA-5464-1 firefox-esr security update
[2023/07/30] DSA-5463-1 thunderbird security update
[2023/07/30] DSA-5462-1 linux security update
[2023/07/30] DSA-5461-1 linux security update
[2023/07/26] DSA-5460-1 curl security update
[2023/07/25] DSA-5459-1 amd64-microcode security update
[2023/07/25] DSA-5458-1 openjdk-17 security update
[2023/07/22] DSA-5457-1 webkit2gtk security update
[2023/07/20] DSA-5456-1 chromium security update
[2023/07/17] DSA-5455-1 iperf3 security update
[2023/07/16] DSA-5454-1 kanboard security update
[2023/07/16] DSA-5453-1 linux security update
[2023/07/14] DSA-5452-1 gpac security update
[2023/07/09] DSA-5451-1 thunderbird security update
```

<!-- source:en p57 unit:379 -->

## 8. . Debianロードマップ {#8-debian-roadmap}

<!-- source:en p57 unit:380 -->

現在、RK の RK 範囲でサポートされている公式 Debian バージョンは、ストレッチ (9) から bookworm (12) まで、メンテナンスの主な焦点はブルズアイ (11).

<!-- source:en p57 unit:381 -->

| バージョン | Debian リリース | SDKリリース | ソリューション |
| --- | --- | --- | --- |
| ストレッチ (9) | 2017-06-17 | 2018-06-20 | 2022-07-01 |
| ビュザー (10) | 2019-07-06 | 2020-12-11 | 2024-06-30 |
| ブルズアイ (11) | 2021-08-14 | 2022-01-15 | ~ 2026 |
| ブックワーム (12) | 2023-06-10 | 2023 Q4 | ~ 2028 |

<!-- source:en p57 unit:382 -->

Debian LTS のバージョンは 2 年ごとに更新されます。 特定の参照については、公式の Debian リリース情報を参照してください。Debian-Release

<!-- source:en p57 unit:383 -->

## 9. . Debian のFAQ {#9-debian-faq}

<!-- source:en p57 unit:384 -->

このセクションでは、主にDebian GNU/Linux に関する一般的な質問を Rockchip プラットフォームで保護します。他の参照は Debian の公式 FAQ で利用できます。

<!-- source:en p57 unit:385 -->

### 9.1 「noexec または nodev」 の課題をエンカウンター {#91-encountering-noexec-or-nodev-issues}

<!-- source:en p57 unit:386 -->

```text
noexec or nodev issue /usr/share/debootstrap/functions: line 1450:
..../rootfs/ubuntu-build-service/buster-desktop-arm64/chroot/test-dev-null:
Permission denied E: Cannot install into target '/rootfs/ubuntu-build-
service/buster-desktop-arm64/chroot' mounted with noexec or nodev
```

<!-- source:en p57 unit:387 -->

決断:

<!-- source:en p57 unit:388 -->

```text
mount -o remount,exec,dev xxx
```

<!-- source:en p57 unit:389 -->

(xxx はプロジェクトディレクトリパスで、recompile が返ってくる)

<!-- source:en p57 unit:390 -->

また、他のコンパイル例外に遭遇した場合は、まずext2/ext4 のファイルシステムタイプの使用を除外します。

<!-- source:en p57 unit:391 -->

### 9.2 「Base Debian」のダウンロードに関する問題 {#92-issues-with-downloading-base-debian}

<!-- source:en p57 unit:392 -->

外国のウェブサイトにアクセスしてベースDebianをコンパイルする必要があり、中国国内の外部ウェブサイトにアクセスする際に頻繁にダウンロード失敗:Debianはライブビルドを使用し、ミラーソースは以下のように国内に変更することができます。

<!-- source:en p58 unit:393 -->

```text
32位系统：

+++ b/ubuntu-build-service/{buster/bullseye}-desktop-armhf/configure
@@ -11,6 +11,11 @@ set -e
 echo "I: create configuration"
 export LB_BOOTSTRAP_INCLUDE="apt-transport-https gnupg"
 lb config \
+ --mirror-bootstrap "http://mirrors.ustc.edu.cn/debian" \
+ --mirror-chroot "http://mirrors.ustc.edu.cn/debian" \
+ --mirror-chroot-security "http://mirrors.ustc.edu.cn/debian-security" \
+ --mirror-binary "http://mirrors.ustc.edu.cn/debian" \
+ --mirror-binary-security "http://mirrors.ustc.edu.cn/debian-security" \
  --apt-indices false \
  --apt-recommends false \
  --apt-secure false \

  64位系统：
  --- a/ubuntu-build-service/{buster/bullseye}-desktop-arm64/configure
+++ b/ubuntu-build-service/{buster/bullseye}-desktop-arm64/configure
@@ -11,6 +11,11 @@ set -e
 echo "I: create configuration"
 export LB_BOOTSTRAP_INCLUDE="apt-transport-https gnupg"
 lb config \
+ --mirror-bootstrap "http://mirrors.ustc.edu.cn/debian" \
+ --mirror-chroot "http://mirrors.ustc.edu.cn/debian" \
+ --mirror-chroot-security "http://mirrors.ustc.edu.cn/debian-security" \
+ --mirror-binary "http://mirrors.ustc.edu.cn/debian" \
+ --mirror-binary-security "http://mirrors.ustc.edu.cn/debian-security" \
  --apt-indices false \
```

<!-- source:en p58 unit:394 -->

```text
--apt-recommends false \
--apt-secure false \
```

<!-- source:en p58 unit:395 -->

他のネットワークの問題でパッケージのダウンロードが防止されると、[バイドゥクラウドディスク](https://eyun.baidu.com/s/3bqwrvo7)に共有されたパッケージがあらかじめコンパイル済みです。 ディレクトリに置き、次のステップを直接進めます。

<!-- source:en p58 unit:396 -->

### 9.3 異常な操作によるエラーマウント/dev {#93-error-mounting-dev-due-to-abnormal-operations}

<!-- source:en p58 unit:397 -->

例えば、「askpassコマンド」や「1つ使えない」といった問題に遭遇

<!-- source:en p58 unit:398 -->

コンパイルプロセス(CTRL+C)中に異常な動作が頻繁に行われる可能性があるため、上記のエラーにつながります。 下記の方法で修正できます。

<!-- source:en p58 unit:399 -->

```text
sudo -S umount /dev
```

<!-- source:en p58 unit:400 -->

### 9.4 /dev の複数のマウントのキャッシュエラーの問題 {#94-issues-with-multiple-mounts-causing-errors-in-dev}

<!-- source:en p58 unit:401 -->

例えば、エラーの発生を <code>sudo: unable to allocate pty: No such device</code>.

<!-- source:en p58 unit:402 -->

コンパイルプロセス中に複数のマウントが発生した原因は、上記のエラーにつながる可能性があります。 以下に示す手順で修正できます。

<!-- source:en p58 unit:403 -->

```text
ssh <⽤⼾名>@<IP地址> -T sudo -S umount /dev -l
```

<!-- source:en p59 unit:404 -->

### 9.5 システム情報の表示方法 {#95-how-to-view-system-information}

<!-- source:en p59 unit:405 -->

#### 9.5.1 システムのDebianバージョンを確認する方法 {#951-how-to-check-the-debian-version-of-the-system}

<!-- source:en p59 unit:406 -->

```text
root@linaro-alip:~# cat /etc/debian_version
11.1
```

<!-- source:en p59 unit:407 -->

#### 9.5.2 DebianがX11またはWaylandを使用しているかどうかを確認する方法 {#952-how-to-check-if-debian-is-using-x11-or-wayland}

<!-- source:en p59 unit:408 -->

X11 システムで:

<!-- source:en p59 unit:409 -->

```text
$ echo $XDG_SESSION_TYPE
x11
```

<!-- source:en p59 unit:410 -->

ウェイランドシステム:

<!-- source:en p59 unit:411 -->

```text
$ echo $XDG_SESSION_TYPE
wayland
```

<!-- source:en p59 unit:412 -->

#### 9.5.3 システムの状態を確認する方法 {#953-how-to-check-system-partition-status}

<!-- source:en p59 unit:413 -->

```text
root@linaro-alip:~# parted -l

Model: MMC BJTD4R (sd/mmc)
Disk /dev/mmcblk0: 31.3GB
Sector size (logical/physical): 512B/512B
Partition Table: gpt
Disk Flags:

Number  Start   End     Size    File system  Name      Flags
 1      8389kB  12.6MB  4194kB               uboot
 2      12.6MB  16.8MB  4194kB               misc
 3      16.8MB  83.9MB  67.1MB               boot
 4      83.9MB  218MB   134MB                recovery
 5      218MB   252MB   33.6MB               backup
 6      252MB   15.3GB  15.0GB  ext4         rootfs
 7      15.3GB  15.4GB  134MB   ext2         oem
 8      15.6GB  31.3GB  15.6GB  ext2         userdata
```

<!-- source:en p59 unit:414 -->

#### 9.5.4 SSHサービス例外 {#954-ssh-service-exception}

<!-- source:en p59 unit:415 -->

Debian10 以前のバージョンで存在する問題です。 /etc/rc.local に次のものを追加します。

<!-- source:en p60 unit:416 -->

```text
#!/bin/sh -e
#
# rc.local
#
# This script is executed at the end of each multiuser runlevel.
# Make sure that the script will "exit 0" on success or any other
# value on error.
#
# In order to enable or disable this script just change the execution
# bits.
#
# By default this script does nothing.
# Generate the SSH keys if non-existent
if [ ! -f /etc/ssh/ssh_host_rsa_key ]
then
    # else ssh service start in dpkg-reconfigure will fail
    systemctl stop ssh.socket||true
    dpkg-reconfigure openssh-server
fi

exit 0
```

<!-- source:en p60 unit:417 -->

### 9.6 Debian11 ベース パッケージコンパイル 失敗 {#96-debian11-base-package-compilation-failure}

<!-- source:en p60 unit:418 -->

以下のようなエラーをカウント:

<!-- source:en p60 unit:419 -->

```text
W: Failure trying to run:  /sbin/ldconfig
W: See //debootstrap/debootstrap.log for details
```

<!-- source:en p60 unit:420 -->

主要な要件は、PCのカーネルバージョンが5.10 +である必要があることです。これはQEMUの古いバージョンに存在するバグです。 主要な解決策は2つです。PCのカーネルバージョンは5.10以上の要件を満たしている必要があります。 PCカーネルバージョンをチェック

<!-- source:en p60 unit:421 -->

```text
cat /proc/version
Linux version 5.13.0-39-generic
```

<!-- source:en p60 unit:422 -->

システムのQEMUをQEMU参照してください。

<!-- source:en p61 unit:423 -->

### 9.7 Debian deb パッケージの抽出、変更、再パッケージ方法 {#97-method-for-extracting-modifying-and-re-packaging-debian-deb-packages}

<!-- source:en p61 unit:424 -->

既存のデブパッケージを変更して再パッケージしたい場合は、次の手順に従ってください。

<!-- source:en p61 unit:425 -->

```text
# Extract the package files into the extract directory
dpkg -X xxx.deb extract/

# Extract the package control information into extract/DEBIAN/
dpkg -e xxx.deb extract/DEBIAN/

# Modify the file XXX

# Repackage the modified content to generate a deb package
dpkg-deb -b extract/ .
```

<!-- source:en p61 unit:426 -->

### 9.8 Debianでスワップパーティションを追加する方法 {#98-how-to-add-a-swap-partition-in-debian}

<!-- source:en p61 unit:427 -->

システムの物理メモリが不足しているとき、現在実行中のプログラムで使用するためにDebianのスワップ仮想メモリパーティションを増やすことができます。 例えば、2G仮想メモリを作成します。 スワップファイルを作成する

<!-- source:en p61 unit:428 -->

```text
cd /opt
mkdir swap
dd if=/dev/zero of=swapfile bs=1024 count=2000000
# count represents the size, which is 2G here.
```

<!-- source:en p61 unit:429 -->

ファイルをスワップファイルに変換する

<!-- source:en p61 unit:430 -->

```text
sudo mkswap swapfile
```

<!-- source:en p61 unit:431 -->

スワップファイルを有効にします

<!-- source:en p61 unit:432 -->

```text
swapon /opt/swapfile

To deactivate:
swapoff /opt/swapfile
```

<!-- source:en p61 unit:433 -->

起動後に自動的にマウントするには、/etc/fstab ファイルにそれを追加できます。例えば: /opt/swapfile スワップ デフォルトは 0 0 です。効果がかかる場合は検証します

<!-- source:en p62 unit:434 -->

```text
root@linaro-alip:/opt# free -h
               total        used        free      shared  buff/cache   available
Memory:      1.9Gi       390Mi        91Mi        75Mi       1.5Gi       1.4Gi
Swap:       1.9Gi          0B       1.9Gi
```

<!-- source:en p62 unit:435 -->

### 9.9 Debian 5月トリガー表示サービスの再起動でシステム更新 {#99-first-system-update-on-debian-may-trigger-display-service-restart}

<!-- source:en p62 unit:436 -->

様々なチップとの互換性のために、一般的なDebianは、 /etc/init.d/rockchip.sh がチップに基づいて初めて実行されるとき、libmali isp などのさまざまな差動パッケージをインストールします。 インストール後、表示サービスは再起動されます。 スタンドアローンプロジェクトでは、画像処理中にこの違いを処理できます。

<!-- source:en p62 unit:437 -->

### 開発者のlibGL関連dri.soの呼び出しによる9.10の問題 {#910-issues-with-libgl-related-driso-invocation-in-debian}

<!-- source:en p62 unit:438 -->

説明は、次のようにします。 EGLは、XウィンドウシステムをターゲットとするARMプラットフォーム用のOpenGLの拡張です。x86のgRXライブラリと機能的に同等です。 Xorg は、デフォルトロードで、ドライバのモデセッティングを使用します。 libglx.so (GRX を無効にすると、起動に失敗するグルックス環境を検出するアプリケーションがいくつか発生します)、libglx.so はシステム内のdri実装ライブラリを検索します。 しかし、Xorg 2DアクセラレーションはDRMをベースに直接行われ、driライブラリを実装していないため、起動時にlibglx.soに次のエラーが報告されます。

<!-- source:en p62 unit:439 -->

```text
AIGLX error: dlopen of /usr/lib/aarch64-linux-gnu/dri/rockchip_dri.so failed
```

<!-- source:en p62 unit:440 -->

システムの運用に影響を及ぼさないため、処理する必要はありません。 そのため、起動時に以下のエラーを報告する場合があります。処理する必要がなく、アプリケーションの動作に影響を及ぼすことはありません。

<!-- source:en p62 unit:441 -->

```text
libGL error: unable to load driver: rockchip_dri.so
libGL error: driver pointer missing
libGL error: failed to load driver: rockchip
```

<!-- source:en p62 unit:442 -->

### 9.11 ハードウェアマウスレイヤーの確認方法は、Debianでアクティブです {#911-how-to-confirm-hardware-mouse-layer-is-active-in-debian}

<!-- source:en p62 unit:443 -->

カーネルのdts設定は、以下のとおりに似たログを設定しています。

<!-- source:en p63 unit:444 -->

```text
root@linaro-alip:~# dmesg |grep cursor
[    2.062561] rockchip-vop2 fe040000.vop: [drm:vop2_bind] Cluster1-win0 as
cursor plane for vp0
[    2.062669] rockchip-vop2 fe040000.vop: [drm:vop2_bind] Cluster0-win0 as
cursor plane for vp1
```

<!-- source:en p63 unit:445 -->

レイヤーが報告されているかどうかを確認するための modetest

<!-- source:en p63 unit:446 -->

```text
102     0       0       0,0             0,0     0               0x00000002
  formats: XR30 AR30 XB30 AB30 XR24 AR24 XB24 AB24 RG24 BG24 RG16 BG16 YU08 YU10
YUYV Y210
  props:
        8 type:
                flags: immutable enum
                enums: Overlay=0 Primary=1 Cursor=2
                value: 2
```

<!-- source:en p63 unit:447 -->

要約がハードウェアマウスレイヤーroot@linaro-alip:~# cat /sys/kernel/debug/dri/0/summary &#124;grep 64 x 64 手順1/2が現在ある場合、それでも問題が発生した場合は、/var/log/drm-cursor.log を異常をチェックしてください。

<!-- source:en p63 unit:448 -->

### 9.12 Debian のログサイズの問題 {#912-log-size-issues-in-debian}

<!-- source:en p63 unit:449 -->

Debian はログファイルを管理するために特にログロテートを提供します。 ログローテートは、多くのログファイルを生成するシステム用のログファイルの管理を簡素化するように設計されています。 ログローテートは、自動回転、圧縮、削除、およびログ関連メールの送信をサポートしています。 ログロテートは、毎日、週単位、月単位、またはログファイルのサイズが特定の値に達すると、毎日実行するように設定できます。 通常、毎日 cron ジョブとして logrotate が設定されています。

<!-- source:en p63 unit:450 -->

```text
apt install -fy logrotate cron
```

<!-- source:en p63 unit:451 -->

### Debian のマルチユーザー ターゲット セットアップによる 9.13 の問題 {#913-issues-with-multi-user-target-setup-in-debian}

<!-- source:en p63 unit:452 -->

システム起動時に、システム化されたプロセスは、/lib/systemd/system/default.target を始動させる試み(通常、グラフィカルインターフェイスシステム用の「graphical.target」へのリンク)。 下記のコマンドでステータスを取得できます。

<!-- source:en p63 unit:453 -->

```text
systemctl get-default
graphical.target
```

<!-- source:en p63 unit:454 -->

マルチユーザーモード(コンマンドラインシステム)の設定

<!-- source:en p63 unit:455 -->

```text
systemctl set-default multi-user.target
```

<!-- source:en p63 unit:456 -->

再起動後、インターフェイスはロゴに立ち往生するのがわかります。システムに入ることができません。

<!-- source:en p64 unit:457 -->

通常のシステム起動シーケンスは、sysinit->multi-user->graphicです。 複数 user.target に設定すると、グラフィカルインターフェイスが起動されていないことを意味します。 この時点で、VT2(ターミナルインタラクションが有効になっている必要があります)は、カーネルが次の2つのマクロを有効にする必要があることを意味します。

<!-- source:en p64 unit:458 -->

```text
CONFIG_FRAMEBUFFER_CONSOLE=y
CONFIG_VT=y
```

<!-- source:en p64 unit:459 -->

### 9.14 Debian ユーザー名とパスワード {#914-debian-username-and-password}

<!-- source:en p64 unit:460 -->

システムのデフォルトユーザー名とパスワードは、 <code>linaro</code> とりあえず <code>linaro</code>それぞれ。 とりあえず <code>root</code> パスワードなしでアカウントにログインでき、コマンドラインで切り替えることができます。 <code>sudo su</code>.

<!-- source:en p64 unit:461 -->

### 9.15 Debian XFCEデスクトップアイコンダブルクリック例外 {#915-debian-xfce-desktop-icon-double-click-exception}

<!-- source:en p64 unit:462 -->

XFCEデスクトップは、チェックでバイパスできるネイティブバグを持っています <code>Settings--- &gt;Desktop---&gt;Icons</code> 選択する <code>Single-click to activate items</code>.

<!-- source:en p64 unit:463 -->

### 9.16 クロムブラウザはコマンドラインフラグを持つ: --no-sandbox {#916-chromium-browser-will-have-command-line-flag-no-sandbox}

<!-- source:en p64 unit:464 -->

ハードウェア非アクセラレーションを使用しない限り、公式ネイティブブラウザバージョン。 それ以外の場合は、カスタムブラウザのバージョンが起動する必要があります <code>-no-sandbox</code> パラメーターは、サンドボックスが許可管理のため、ファイルアクセスを制御するため、サンドボックスなしでハードウェアノードへのアクセスを許可し、ハードアクセラレーションを実現できます。

<!-- source:en p64 unit:465 -->

### 9.17 DebianシステムX11のDRI2延長サポートの設定 {#917-setting-up-dri2-extension-support-in-debian-system-x11}

<!-- source:en p64 unit:466 -->

SDK と Mali GPU ライブラリの glmark2-es2 は、dri2 インターフェイスを介して表示を送信します。

<!-- source:en p64 unit:467 -->

特定の実装の詳細については、xserver の関連コードを参照することができます。: ./hw/xfree86/drivers/modesetting/dri2.c ms_dri2_get_msc ms_dri2_schedule_wait_msc

<!-- source:en p64 unit:468 -->

以下のログでXserverがサポートしているDRI2がどのログであるかを確認することができます。

<!-- source:en p64 unit:469 -->

```text
root@linaro-alip:/# grep -i dri2 /var/log/Xorg.0.log
[    47.696] (II) modeset(0): [DRI2] Setup complete
[    47.699] (II) modeset(0): [DRI2]   DRI driver: rockchip
[    47.712] (II) modeset(0): [DRI2]   VDPAU driver: rockchip
[    48.502] (II) Initializing extension DRI2
```

<!-- source:en p64 unit:470 -->

DRI2 のコードスニペットは、以下にdri2-test.cという名前の

<!-- source:en p64 unit:471 -->

```text
#include <stdlib.h>
#include <stdio.h>
```

<!-- source:en p65 unit:472 -->

```text
#include <xcb/xcb.h>
#include <xcb/dri2.h>
#include <X11/Xlib.h>
#include <X11/Xlib-xcb.h>

int main(void)
{
    xcb_connection_t *c;
    xcb_dri2_connect_cookie_t cookie;
    xcb_dri2_connect_reply_t *reply;
    Display *display = XOpenDisplay(NULL);
    Window window = DefaultRootWindow(display);
    c = XGetXCBConnection(display);
    cookie = xcb_dri2_connect(c, window, XCB_DRI2_DRIVER_TYPE_DRI);
    reply = xcb_dri2_connect_reply(c, cookie, 0);
    printf("%s[%d] device(%s)\n", __func__, __LINE__,
xcb_dri2_connect_device_name (reply));
    c = xcb_connect(NULL, NULL);
    xcb_screen_t *screen = xcb_setup_roots_iterator(xcb_get_setup(c)).data;
    cookie = xcb_dri2_connect(c, screen->root, XCB_DRI2_DRIVER_TYPE_DRI);
    reply = xcb_dri2_connect_reply(c, cookie, 0);
    printf("%s[%d] device(%s)\n", __func__, __LINE__,
xcb_dri2_connect_device_name (reply));
    return 0;
}
```

<!-- source:en p65 unit:473 -->

コンパイルとテスト:

<!-- source:en p65 unit:474 -->

```text
$ gcc dri2-test.c -lxcb -lxcb-dri2 -lX11 -lX11-xcb -o dri2-test
$ ./dri2-test
main[21] device(/dev/dri/card0)
main[27] device(/dev/dri/card0)
```

<!-- source:en p65 unit:475 -->

### 9.18 DebianにGCCツールチェーンをインストールする {#918-installing-gcc-toolchain-on-debian}

<!-- source:en p65 unit:476 -->

インストールする次のコマンドを実行します。

<!-- source:en p65 unit:477 -->

```text
apt update && apt install -y build-essential manpages-dev
```

<!-- source:en p65 unit:478 -->

インストール後、GCCバージョンを確認します。

<!-- source:en p66 unit:479 -->

```text
root@linaro-alip:/# gcc -v
Using built-in specs.
COLLECT_GCC=gcc
COLLECT_LTO_WRAPPER=/usr/lib/gcc/aarch64-linux-gnu/10/lto-wrapper
Target: aarch64-linux-gnu
Configured with: ../src/configure -v --with-pkgversion='Debian 10.2.1-6' --with-
bugurl=file:///usr/share/doc/gcc-10/README.Bugs --enable-
languages=c,ada,c++,go,d,fortranx
Thread model: posix
Supported LTO compression algorithms: zlib zstd
gcc version 10.2.1 20210110 (Debian 10.2.1-6)
```

<!-- source:en p66 unit:480 -->

### 9.19 自動完了なしでパッケージのDebianのインストール {#919-debian-installation-of-packages-without-auto--completion}

<!-- source:en p66 unit:481 -->

これは、すべての主要なLinuxディストリビューションがbash-completionパッケージの手動インストールを必要とするLinuxシステムのための一般的な操作です。 特定の操作については、一般的には、Baidu の詳細は、以下を含む:

<!-- source:en p66 unit:482 -->

```text
sudo apt-get install bash-completion
source /etc/bash_completion
```

<!-- source:en p66 unit:483 -->

### 9.20 Debian X11システムでDRI3延長をサポート {#920-supporting-dri3-extension-in-debian-x11-system}

<!-- source:en p66 unit:484 -->

DRI3 拡張は X11 の一部であり、直接レンダリングのための改善されたサポートを提供します。 Debian システムでは、DRI3 はデフォルトで有効になっています。 低レベルのプロトコルなので、外部呼び出しなしで直接実行されるわけではありません。 アプリケーションで DRI3 拡張子を使用するには、対応するインタフェースを呼び出すために、DRI3 の関連文書を参照し、コードを書く必要があります。 例えば、XCB(XプロトコルC言語結合)ライブラリが提供するDRI3インターフェイスを使用できます。 以下は、Debianシステムにこれらのインタフェースをインストールし、表示する方法に関する手順です。XCB DRI3開発ライブラリをインストールしてlibxcb-dri3開発ライブラリをインストールするには、次のコマンドを使用します。

<!-- source:en p66 unit:485 -->

```text
sudo apt-get install libxcb-dri3-dev
```

<!-- source:en p66 unit:486 -->

アプリケーションでDRI3関連の機能を使うことができるように、必要なライブラリとヘッダーファイルをインストールします。 DRI3インターフェイスを見る

<!-- source:en p67 unit:487 -->

DRI3 インターフェイスの定義と利用可能な機能を表示するには、dri3.h ヘッダーファイルをチェックすることができます。

<!-- source:en p67 unit:488 -->

```text
vi /usr/include/xcb/dri3.h
```

<!-- source:en p67 unit:489 -->

このファイルは、DRI3 インターフェイスの特定の実装が含まれています。これにより、アプリケーションで DRI3 拡張を使用する方法が理解できます。 これらの手順に従って、DebianシステムでDRI3拡張機能を活用し、グラフィックアプリケーションを開発または改善することができます。 アプリケーションを記述するとき、XCB および DRI3 の公式のドキュメントを参照して、これらのインターフェイスの正しいかつ効率的な使用を確保してください。

<!-- source:en p67 unit:490 -->

### 9.21 コマンド ライン モードにブートするシステムを設定する方法 {#921-how-to-set-up-the-system-to-boot-into-command-line-mode}

<!-- source:en p67 unit:491 -->

一般的なアプローチは: アンインストールします。 xserver 有効 CONFIG_FRAMEBUFFER_CONSOLE、CONFIG_DRM_FBDEV_EMULATION、CONFIG_VT、CONFIG_VT_CONSOLE カーネルで

<!-- source:en p67 unit:492 -->

### 9.22 スクリーンの回転を構成する方法 {#922-how-to-configure-screen-rotation}

<!-- source:en p67 unit:493 -->

/etc/X11/xorg.conf.d/20-modesetting.conf を参照

<!-- source:en p67 unit:494 -->

```text
...
Section "Screen"
    Identifier  "Default Screen"
    Device      "Rockchip Graphics"
    Monitor     "Default Monitor"
    DefaultDepth        24
    SubSection "Display"
            Depth       24
            Modes       "1024x600"
    EndSubSection
EndSection

### Valid values for rotation are "normal", "left", "right"
Section "Monitor"
    Identifier  "HDMI-A-1"
    Option      "Rotate" "inverted"
    Option      "Position" "0x0"
EndSection
Section "Monitor"
    Identifier  "DSI-1"
    Option      "Rotate" "left"
    Option      "Position" "0x0"
```

<!-- source:en p68 unit:495 -->

```text
EndSection
```

<!-- source:en p68 unit:496 -->

### 9.23 Debian の非黒スクリーン機能の実装 {#923-implementing-non-black-screen-feature-in-debian}

<!-- source:en p68 unit:497 -->

Xサービスの起動からデスクトップアプリケーションの表示(デスクトップアプリケーション自体の時間の消費)に黒い画面が発生します。 今回ロゴを維持したい場合、次の方法で追加できます。 /usr/bin/X の Xorg.wrap を実行する前に、次のようにします。

<!-- source:en p68 unit:498 -->

```text
export XSERVER_FREEZE_DISPLAY=/.freeze_xserver
touch $XSERVER_FREEZE_DISPLAY
$(sleep 6; rm $XSERVER_FREEZE_DISPLAY)&
```

<!-- source:en p68 unit:499 -->

6秒間フリーズし、デスクトップを表示します。 凍結の持続期間は、特定の製品要件に応じて合理的に変更することができます。

<!-- source:en p68 unit:500 -->

```text
{
        export XSERVER_FREEZE_DISPLAY=/.freeze_xserver
        touch $XSERVER_FREEZE_DISPLAY
        while sleep .5; do
                pgrep panel && break # Wait for the status bar service
        done
        sleep 2 # Wait for the status bar to be drawn
        rm $XSERVER_FREEZE_DISPLAY
}&
```

<!-- source:en p68 unit:501 -->

### 9.24 Debianシステムでデスクトップマウスポインターディスプレイを削除する方法 {#924-how-to-remove-desktop-mouse-pointer-display-on-debian-system}

<!-- source:en p68 unit:502 -->

ネイティブ・メカニズムは、主にタッチをサポートしないアプリケーションに対応するために設計されており、Xserverは最初のタッチイベントをマウスイベントに強制的に変換します。 これをバイパスしたい場合は、次の3つのメソッドを試すことができます。 透明なマウステーマ(特定の場合は、オンラインで検索してください) hw/xfree86/drivers/modesetting/drmmode_display.cのソースコードを変更し、drmModeSetCursorとdrmModeMoveCursorへの呼び出しを削除し、SDKにDRM-cursorライブラリが含まれている場合は、 /etc/drm-cursor.confを変更し、hide=1を追加します

<!-- source:en p69 unit:503 -->

### コンパイルと移植のための9.25ステップ rkaiq/rkisp Debianのリポジトリ {#925-steps-for-compiling-and-porting-rkaiqrkisp-repository-in-debian}

<!-- source:en p69 unit:504 -->

rkaiq/rkisp の機能を正しくポートする方法は、通常、Buildroot でデビアへデバッグされますか?

<!-- source:en p69 unit:505 -->

#### 9.25.1 ステップの概要 {#9251-overview-of-steps}

<!-- source:en p69 unit:506 -->

例えば、RK3588チップはGCCとGLIBCの低バージョンを使用して、サードパーティシステムにポートを生成できます。 ステップ1:ビルドルートの設定を変更して、GCC 8をサポート

<!-- source:en p69 unit:507 -->

```text
diff --git a/configs/rockchip/chips/rk3588.config
b/configs/rockchip/chips/rk3588.config
index f806813a6e..affb5e71ad 100644
--- a/configs/rockchip/chips/rk3588.config
+++ b/configs/rockchip/chips/rk3588.config
@@ -1,4 +1,4 @@
-BR2_cortex_a76_a55=y
+BR2_cortex_a72_a53=y
 BR2_PACKAGE_RK3588=y
 BR2_ROOTFS_OVERLAY+="board/rockchip/rk3588/fs-overlay/"
 BR2_TARGET_GENERIC_HOSTNAME="rk3588"
diff --git a/package/gcc/Config.in.host b/package/gcc/Config.in.host
index 7556e1ece6..c917823f57 100644
--- a/package/gcc/Config.in.host
+++ b/package/gcc/Config.in.host
@@ -17,7 +17,6 @@ config BR2_GCC_VERSION_ARC
 config BR2_GCC_VERSION_8_X
    bool "gcc 8.x"
-   depends on !BR2_ARCH_NEEDS_GCC_AT_LEAST_9
    # ARC HS48 rel 31 only supported by gcc arc fork.
    depends on !BR2_archs4x_rel31
    select BR2_TOOLCHAIN_GCC_AT_LEAST_8
```

<!-- source:en p69 unit:508 -->

ステップ2:コンパイル時にデフォルトでGCC 8とGLIBC 2.28を使用するビルドルートの設定を設定します。

<!-- source:en p69 unit:509 -->

```text
buildroot#cat configs/rockchip_rk3588_glibc2.28_defconfig

#include "../rockchip_rk3588_defconfig"
BR2_GCC_VERSION_8_X=y
BR2_PACKAGE_GLIBC_2_28=y
```

<!-- source:en p69 unit:510 -->

ステップ3: ビルドルートを使用して、対応する設定でコンパイルします。 ビルドルート環境を設定し、カメラエンジン-rkaiqモジュールをコンパイルします。

<!-- source:en p70 unit:511 -->

```text
<SDK>#source buildroot/envsetup.sh rockchip_rk3588_glibc2.28
<SDK>## cd buildroot
buildroot# make camera-engine-rkaiq
```

<!-- source:en p70 unit:512 -->

コンパイル後、生成されたファイルをポートします(例、 <code>output/rockchip_rk3588_glibc2.28/build/camera-engine-rkaiq-1.0/camera-engine- rkaiq-1.0.tar</code>) Debian システムへ。

<!-- source:en p70 unit:513 -->

### 9.26 DebianでオフラインのDebパッケージをダウンロードする方法 {#926-how-to-download-offline-deb-packages-in-debian}

<!-- source:en p70 unit:514 -->

```text
root@linaro-alip:/# apt-get download <package name>
```

<!-- source:en p70 unit:515 -->

### 9.27 Debianで glibc のバージョンを確認する方法 {#927-how-to-check-the-version-of-glibc-in-debian}

<!-- source:en p70 unit:516 -->

```text
root@linaro-alip:/# ldd --version
ldd (Debian GLIBC 2.31-13+deb11u7) 2.31

# /lib/libc.so.6
GNU C Library (GNU libc) stable release version 2.35.
```

<!-- source:en p70 unit:517 -->

### 9.28 Debian システム スクリーンの分割のためのサポート {#928-debian-system-support-for-screen-splitting}

<!-- source:en p70 unit:518 -->

顧客の画面は3840x2160の決断の物理的な割れ目スクリーンです3840x720に分けます。 根本的な出力解像度は、画面を明るくするために3840x2160でなければなりませんが、ライト画面は720部分のみを表示し、マウスがスクロールできるが表示できない下部の1440解像度で表示されます。

<!-- source:en p70 unit:519 -->

最新xserverは、パディングサポートを追加しました。

<!-- source:en p70 unit:520 -->

設定方法:

<!-- source:en p70 unit:521 -->

```text
+++ b/overlay/etc/X11/xorg.conf.d/20-modesetting.conf
@ -2,6 +2,9 @ Section "Device"
Identifier "Rockchip Graphics"
Driver "modesetting"

+ Option "VirtualSize" "LVDS-1:3840x720"
+ Option "Padding" "LVDS-1:0,1440,0,0"
```

<!-- source:en p71 unit:522 -->

/etc/X11/xorg.conf.d/20-modesetting.confは、上記の方法に従って変更する必要があります。 VirtualSize は、アプリケーションが参照したい解像度で構成され、ピクセルの順にパディングを設定して、トップからボトムまで切り離し、左から右へ切り離します。 画面のテキストがクリアされていない場合は、パディング順を右上下オプション「バーチャル サイズ」 "DSI-1:1920x316" オプション "Padding" "DSI-1:0,0,0,764" マウスは比較的移動し、通常は特別な変更を必要としません。 比率または位置オフセットがある場合、ソフトウェアマウス(カーネルの dts 設定)に変更するか、上層のモデセットで SWcursor を設定できます。 カーネルのdtsでカーソル削除を検索します。

<!-- source:en p71 unit:523 -->

```text
kernel/arch/arm64/boot/dts/rockchip# ag cursor
rk3566-evb2-lp4x-v10-linux.dts
12:     cursor-win-id = <ROCKCHIP_VOP2_CLUSTER0>;
```

<!-- source:en p71 unit:524 -->

または:

<!-- source:en p71 unit:525 -->

```text
--- a/overlay/etc/X11/xorg.conf.d/20-modesetting.conf
+++ b/overlay/etc/X11/xorg.conf.d/20-modesetting.conf
@@ -2,6 +2,8 @@ Section "Device"
     Identifier  "Rockchip Graphics"
     Driver      "modesetting"

+    Option      "SWcursor"       "TRUE"
```

<!-- source:en p71 unit:526 -->

### 9.29 Debian XFCE4デスクトップ ロック スクリーンの特徴の効果が大きい {#929-debian-xfce4-desktop-lock-screen-feature-ineffective}

<!-- source:en p71 unit:527 -->

右上隅にあるXFCEデスクトップのロック画面機能は、ライトロッカーパッケージのインストールが必要です。

<!-- source:en p71 unit:528 -->

```text
sudo apt install -y light-locker
```

<!-- source:en p71 unit:529 -->

### 9.30 PC上でUbuntu 24.04のDebianの問題コンパイル {#930-compiling-debian-issues-for-ubuntu-2404-on-pc}

<!-- source:en p71 unit:530 -->

/sbin/ldconfig で問題が発生した場合は、QEMU 環境の不適切な設定による可能性があります。 この問題を解決するには、SDK内のデバイス/ロックチップ/common/tools/x86_64/qemu-aarch64-staticディレクトリにQEMU実行可能を置き換えて、システムを再始動してください。 交換する前に、必ずその旨を確かめてください。

<!-- source:en p72 unit:531 -->

関連するファイルをバックアップしました。 現時点では、V8.1.1 以降 QEMU のバージョンが旧バージョンの ldconfig と互換性の問題があることに注意してください。 詳しくは公式バグ報告 #2072564 をご覧ください。

<!-- source:en p72 unit:532 -->

## 日 時 Debian サードパーティオープンソース ソフトウェアとライセンス情報 {#10-debian-third-party-open-source-software-and-license-information}

<!-- source:en p72 unit:533 -->

Debian のオープンソース情報は、こちらで説明しています。公式サイトの法的情報を参照してください。

<!-- source:en p72 unit:534 -->

## 11.11.11 Debian リファレンス {#11-debian-references}

<!-- source:en p72 unit:535 -->

公式のDebianドキュメントdebian-docsを参照する 公式の安定型Debianパッケージパッケージを参照

### ソースリンクインデックス {#source-link-index}

- [https://wiki.debian.org/LTS](https://wiki.debian.org/LTS)

- [https://salsa.debian.org/live-team/live-build](https://salsa.debian.org/live-team/live-build)

- [https://live-team.pages.debian.net/live-manual/](https://live-team.pages.debian.net/live-manual/)

- [https://packages.debian.org/buster/git-core](https://packages.debian.org/buster/git-core)

- [https://salsa.debian.org/live-team/live-build.git](https://salsa.debian.org/live-team/live-build.git)

- [https://salsa.debian.org/games-team/glmark2](https://salsa.debian.org/games-team/glmark2)

- [https://openbox.org/help/Contents#rc.xml](https://openbox.org/help/Contents#rc.xml)

- [https://gitlab.freedesktop.org/pipewire/pipewire/-/issues/3463](https://gitlab.freedesktop.org/pipewire/pipewire/-/issues/3463)

- [https://salsa.debian.org/public](https://salsa.debian.org/public)

- [https://baike.baidu.com/item/%E7%AA%97%E5%8F%A3%E7%AE%A1%E7%90%86%E5%99%A8](https://baike.baidu.com/item/%E7%AA%97%E5%8F%A3%E7%AE%A1%E7%90%86%E5%99%A8)

- [https://baike.baidu.com/item/X%20Window](https://baike.baidu.com/item/X%20Window)

- [https://baike.baidu.com/item/%E6%A1%8C%E9%9D%A2%E7%8E%AF%E5%A2%83](https://baike.baidu.com/item/%E6%A1%8C%E9%9D%A2%E7%8E%AF%E5%A2%83)

- [https://baike.baidu.com/item/KDE](https://baike.baidu.com/item/KDE)

- [https://baike.baidu.com/item/OpenGL](https://baike.baidu.com/item/OpenGL)

- [https://browserbench.org/ARES-6/](https://browserbench.org/ARES-6/)

- [https://web.basemark.com/](https://web.basemark.com/)

- [https://browserbench.org/JetStream/](https://browserbench.org/JetStream/)

- [https://browserbench.org/MotionMark1.2/](https://browserbench.org/MotionMark1.2/)

- [https://chromium.github.io/octane/](https://chromium.github.io/octane/)

- [https://browserbench.org/Speedometer2.1/](https://browserbench.org/Speedometer2.1/)

- [https://wiki.debian.org/PanfrostLima](https://wiki.debian.org/PanfrostLima)

- [https://wiki.debian.org/PulseAudio/](https://wiki.debian.org/PulseAudio/)

- [https://www.debian.org/security/](https://www.debian.org/security/)

- [https://wiki.debian.org/DebianReleases](https://wiki.debian.org/DebianReleases)

- [https://www.debian.org/doc/manuals/debian-faq/index.en.html](https://www.debian.org/doc/manuals/debian-faq/index.en.html)

- [https://launchpad.net/~canonical-server/+archive/ubuntu/server-backports](https://launchpad.net/~canonical-server/+archive/ubuntu/server-backports)

- [https://bugs.launchpad.net/ubuntu/+source/qemu/+bug/2072564](https://bugs.launchpad.net/ubuntu/+source/qemu/+bug/2072564)

- [https://www.debian.org/legal/](https://www.debian.org/legal/)

- [https://www.debian.org/doc/devel-manuals#debmake-doc](https://www.debian.org/doc/devel-manuals#debmake-doc)

- [https://packages.debian.org/stable/allpackages](https://packages.debian.org/stable/allpackages)

{% endraw %}
