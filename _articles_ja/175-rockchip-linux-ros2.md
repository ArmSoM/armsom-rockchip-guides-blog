---
title: 'RockchipLinux ROS2: Dockerのクロスコンパイル、ビルドルートの統合とトラブルシューティング'
description: 'RockchipLinux ROS2: Dockerのクロスコンパイル、ビルドルートの統合とトラブルシューティング — V1.1.1'
excerpt: 'RockchipLinux ROS2: Dockerのクロスコンパイル、ビルドルートの統合とトラブルシューティング'
translation_key: 175-rockchip-linux-ros2
slug: 175-rockchip-linux-ros2
lang: ja
date: '2026-10-24'
category: linux
author: ArmSoM 編集部 · Rockchip 資料に基づく
products: []
tags:
- ArmSoM
- Rockchip
- ROS2
- ビルドルート
- ドッカー
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

技術的なプレファス(source p2): RK Linux SDK は、ROS1 ビルドを統合しています。 ROS1 はこのドキュメントの外部にあります。 buildroot/package/rockchip/ros と docs/ を参照してください。 ROS2 では、SDK は依存関係のみを提供し、Docker は ROS2 をビルドし、SDK から ROS2 をデカップリングすることで、アップグレードやメンテナンスが容易になります。 ROS2 参照 [1][2]は、RK の rootfs と実質的に異なる、Dockerfile_ubuntu_arm64_prebuilt[2] などのアーム/aarch64 のクロスコンパイル Docker イメージを提供します。 3つのステップは: python3、弾丸、opencv、eigen などの依存関係を持つ RK Linux SDK を構築します。 Docker と ROS2 を Ubuntu、SDK クロスツールチェーン、Sysroot を使用してビルドします。 Docker を終了し、SDK のルートを再パッケージします。 ソースは、成功したプロキシ、銀河、謙虚で鉄のビルドを報告します。 そのスコープは、RK356x、RK3588および他の arm64 チップで、カーネルバージョンの独立。 これは、ArmSoM ハードウェア検証ではなく、ソーススコープです。

# RockchipLinux ROS2: Dockerのクロスコンパイル、ビルドルートの統合とトラブルシューティング

プラットフォーム参照:CN/EN V1.1.1、RK Linux SDK/Buildroot、RK356x/RK3562の例。 バージョンとPythonの互換性は以下に表示されます。 32ビットのrootfsは、ソースで検証/サポートされていません。 実際のArmSoMボードのSDK、ツールチェーン、およびrootfsを検証します。ハードウェア検証は行いません。 ビルド時間と出力はベンダーの例です。 PDF には技術的な図が含まれています。すべての表とコードは編集可能です。

ソースの曖昧さは保持されます: ドッカーコンテナcpコマンドは、後でros2-build-scripts.tar.gzを要求するが、ros2-sources.tar.gzをコピーします。 名称 build_ros2.sh/build-ros2.sh、pybind11_verdor、cross_compile.mimix/mimix 対クロスコンパイル.mixinは矛盾しています。 これらは検証されたスクリプトではありません。 _FORTIFY_SOURCEを取除くことは保護を弱め、検討を要求できる源のトラブルシューティングの提案です。 書き込みし、システムの変更をスワップする。 どれも実行された。 ソースの作者保存

中国語のコードコメントの補足：Dockerfile はイメージを作成します。二つのイメージアーカイブはビルド済みイメージです。linux-sdk-patches には SDK で不足する可能性のあるパッチがあり、MD5SUM はアーカイブの検証に使います。scripts にはビルドスクリプトとパッチがあり、ソースの依存関係を読み込みます。iron には不足する LTTNG_TOOLS を追加し、newgrp で Docker グループに切り替えます。まずコンテナー ID を取得し、./（カレントディレクトリ）を省略しないでください。ビルドが成功すると例のプロンプトが表示されます。Docker の TRY_RUN 値にはボード上で得た結果を設定します。rootfs コマンドはイメージを再パッケージ化します。strace の例では、ツールチェーンの sysroot/$CMAKE_PREFIX_PATH 以下を誤って探索する様子が示されています。

[ArmSoM Docs](https://docs.armsom.org/)・[ROS2 ドキュメント](https://docs.ros.org/)

## 1. . ROS2の版 {#1-versions-of-ros2}

Rockchip Linux SDK は Buildroot システムに基づいて構築され、ツールチェーンとソフトウェアパッケージは、新しいバージョンに継続的に更新されます。 そのため、ROS2 コンパイル時に最新の SDK がバグが発生することがあります。 コンパイル方法については、ROS2ソースコードの修正版をできるだけ修正して、ROS2 githupからダウンロードし、各ソフトウェアパッケージのバージョン番号を必ず確認してみてください。各バージョンの ROS2 リリースのバージョン番号は以下の通りです。

| ROS2リリースバージョン | バージョン番号 | リンク集 |
| --- | --- | --- |
| フォア | ros2-release-foxy-20230620の特長 | https://github.com/ros2/ros2/releases/tag/release-foxy-20230620 |
| 銀河 | ros2-解放銀河-20221209 | https://github.com/ros2/ros2/releases/tag/release-galactic-20221209 |
| チャンブル | ros2-release-humble-20230724 - スロット2 - リリース - バブル20230724 | https://github.com/ros2/ros2/releases/tag/release-humble-20230724 |
| アイロン | ros2-release-iron-20230912 - リリース - リリース - リリース - リリース - リリース - リリース - リリース - リリース - リリース - リリース - リリース - リリース - リリース - リリース - リリース - リリース - リリース - リリース - リリース - リリース - リリース - リリース - リリース - リリース - リリース - リリース - リリース - リリース - リリース - リリース - リリース - リリース - リリース - リリース - リリース - リリース - リリース - リリース - リリース - リリース - リリース - リリース - リリース - リリース - リリース - リリース - リリース - リリース - リリース - リリース - リリース - リリース - リリース - リリース - リリース - リリース - リリース - リリース - リリース - リリース - リリース - リリース - リリース - リリース - リリース - リリース - リリース - リリース - リリース - リリース - リリース - リリース - リリース - リリース - リリース - リリース - - - - - - - - - - - - - - - - - - - - - - リリース - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - | https://github.com/ros2/ros2/releases/tag/release-iron-20230912 |

RK Linux SDK のバージョンが正常にビルドされた:

| Linux SDKBuildrootVersion のリリース | PythonVersion の使い方 | MatchingDockerイメージ | 備考 |
| --- | --- | --- | --- |
| linux-5.10-スタン-rkr1 | Python 3.10.5 の | ジャンミーロス2ビルド | ros2_dep.config パッチを追加する必要があります |
| linux-4.19-gen-rkr3 の特長 | Python 3.8.6 の | フォカルロス2ビルド | lttng関連のパッチパッケージ:lttng-tools(2.12.3)、lttng-libust(2.12.3)、liburcu(0.13.0)を更新し、有効にする必要がある |

Note: Docker ホストと Target rootfs の Python 版は、32ビットシステムで検証されていない

## 2. . Docker のビルドファイルと手順 {#2-files-and-instructions-of-building-in-docker}

このセクションで説明するパッチ、ドッカー画像、ソースコードは、次のアドレスからダウンロードできます。

```text
https://console.zbox.filez.com/l/iJBMWZ
```

```text
tree
.
├── docker-focal-python38
│   └── rosdep.Dockerfile     # 制作Docker Image的Dockerfile
├── docker-jammy-python310
│   └── rosdep.Dockerfile     # 制作Docker Image的Dockerfile
├── focal-ros2-build.tar.gz   # 根据Dockerfile制作好的Docker Image
├── jammy-ros2-build.tar.gz   # 根据Dockerfile制作好的Docker Image
├── linux-sdk-patches
│   └── buildroot             # RK Linux SDK不同发布版本有可能会缺少的补丁
│       ├── 0001-package-add-libasio.patch
│       └── 0002-configs-rockchip-add-ros2-build-dependencies.patch
├── MD5SUM.txt                # 各压缩包的MD5SUM检验码
├── ros2-build-scripts.tar.gz # 编译脚本及补丁
└── ros2-sources.tar.gz       # ROS2及其部分依赖库的源码包
```

RK Linux SDK の Buildroot ディレクトリでは、ros2_dep.config ファイルがあるか確認します。

```text
ls buildroot/configs/rockchip/ros2_dep.config
buildroot/configs/rockchip/ros2_dep.config

# 如该ros2_dep.config中缺少：LTTNG_TOOLS，⼿动加上（ROS2 iron有依赖）
tail -f buildroot/configs/rockchip/ros2_dep.config
# Required by ros2-iron tracetools; With LTTNG foxy/galactic/humble will build tracetools too.
BR2_PACKAGE_LTTNG_TOOLS=y
BR2_PACKAGE_LTTNG_LIBUST=y
```

そのようなファイルが存在しない場合、ビルドルートディレクトリに次の2つのパッチを追加する必要があります

```text
0001-package-add-libasio.patch
0002-configs-rockchip-add-ros2-build-dependencies.patch
```

lttng-tools(2.12.3)、lttng-libust(2.12.3)、liburcu(0.13.0)がバージョン要件を満たしているかどうかを確認してください

## 3. . 建物の依存関係 ROS2 {#3-dependencies-of-building-ros2}

RK Linux SDK の Buildroot プロジェクトでは、ros2_dep.config は、ROS2 をビルドして実行するために必要な依存パッケージを提供します。これにより、rootf に追加してビルドする必要があります。 例えば、ros2_dep.config を rockchip_rk356x_robot_defconfig に追加します。

```text
git diff
--- a/configs/rockchip_rk356x_robot_defconfig
+++ b/configs/rockchip_rk356x_robot_defconfig
@@ -10,6 +10,7 @@
 #include "wifi.config"
 #include "debug.config"
 #include "bt.config"
+#include "ros2_dep.config"
 BR2_TARGET_GENERIC_HOSTNAME="rk356x_robot"
 BR2_TARGET_GENERIC_ISSUE="Welcome to RK356X Buildroot For Robot"
 BR2_ROOTFS_OVERLAY:="board/rockchip/common/robot/base board/rockchip/common/wifi"
```

根底が完全に建てられれば、次の手順を続行できます。

## 4. . Linux(Ubuntu) PC環境準備 {#4-linux-ubuntu-pc-environment-preparation}

Ubuntu PC に Docker プログラムをインストールします。

```text
sudo apt install docker.io
sudo usermod -aG docker $USER
newgrp docker  # 登录到docker⽤⼾组
```

### 4.1 Docker イメージのインポート {#41-import-docker-image}

RK Linux SDK で構築された Python バージョンを最初にチェックします。

```text
./buildroot/output/rockchip_rk3562_robot/host/bin/python --version
Python 3.10.5
```

Python バージョン番号によると、対応する Docker イメージにマッチします。

| Pythonのバージョン | Dockerイメージのマッチング |
| --- | --- |
| Python 3.10.5 の | ジャンミーロス2ビルド |
| Python 3.8.6 の | フォカルロス2ビルド |

ジャンミーロ2ビルドを選択し、ドッカーコンテナをインポートして入力します。

```text
gunzip jammy-ros2-build.tar.gz
docker image load -i jammy-ros2-build.tar
docker run -it --mount type=bind,source=/home/zsq/29/linux-sdk/buildroot/output/rockchip_rk3562_robot/,target=/buildroot jammy-ros2-build
```

source= は、対応する Linux SDK がビルドした出力ディレクトリの絶対パスに、コンテナを入力すると、デフォルトユーザはビルダーであり、デフォルトパスワードは: lockchip です。

### 4.2 コンパイルスクリプトとソースコードパッケージをコピーする {#42-copy-the-compilation-script-and-source-code-package}

ドッカーコンテナcpコマンドを使用して、必要なファイルをコピーします。

```text
# ⾸先查找已登录的container ID
docker container ls
CONTAINER ID   IMAGE              COMMAND       CREATED          STATUS
PORTS     NAMES
c519d9d668f9   jammy-ros2-build   "/bin/bash"   15 minutes ago   Up 15 minutes
          pedantic_feynman

docker container cp ros2-sources.tar.gz c519d9d668f9:/tmp/
docker container cp ros2-sources.tar.gz c519d9d668f9:/tmp/
```

コンテナでは、それを解凍します。

```text
builder@c519d9d668f9:/opt/ros$ ls /tmp/
ros2-build-scripts.tar.gz  ros2-sources.tar.gz

builder@c519d9d668f9:/opt/ros$ tar zxf /tmp/ros2-build-scripts.tar.gz -C /
builder@c519d9d668f9:/opt/ros$ tar zxf /tmp/ros2-sources.tar.gz -C /

builder@c519d9d668f9:/opt/ros$ ls
cross-compile  foxy  galactic  humble  iron
```

### 4.3 Python バージョン番号をスクリプトで変更する {#43-modify-the-python-version-number-in-the-script}

/opt/ros/cross-compile/cross-compile.mixin と build_ros2.sh をチェックし、Pythonバージョン番号を RK Linux SDK に対応したバージョン番号に変更します。例えば、310 は 38 に変更され、310 は Python 3.10 バージョンを表します。

3.10 修正 3.8

### 4.4 (オプション) Docker で ROS2 をビルドする {#44-optional-build-ros2-in-docker}

最初から Docker イメージを作成する場合は、RK が提供する rosdep.Dockerfile を使うことができます。

```text
docker build -t jammy-ros2-build -f rosdep.Dockerfile ./  # "./"不要少拷⻉了，表⽰当前⽬录
```

### 4.5 (オプション) ソースコードのダウンロード {#45-optional-download-source-code}

他のバージョンのソースコードを自分でダウンロードする必要がある場合は、Docker に入力した後、vcs-import を使うことができます。

```text
cd /opt/ros/foxy
mkdir src
vcs-import -w 10 --retry 10 --skip-existing --recursive src < ros2-release-foxy-20230620/ros2.repos
```

## 5. .. ROS2 をビルドする {#5-build-ros2}

二重チェック: RK Linux SDK は、ros2_dep.config と、rootfs が完全にビルドされ、渡された。 選択した Docker Image は、RK Linux SDK でコンパイルされた Python にマッチします。 必要な ROS2 バージョンを選択し、次のコマンドを順番に実行します。

```text
ls /opt/ros
cross-compile  foxy  galactic  humble  iron
cd /opt/ros/iron
./prepare-source.sh
./build-ros2.sh
# 编译成功后，应有类似提⽰:
...
Summary: 317 packages finished [15min 37s]
...
build ros quit & cleanup
```

Note: コンパイルされた対象ファイルは /buildroot/target/opt/ros ディレクトリにあります。 中間コンパイルプロセスは /buildroot/build/ros ディレクトリに保存されます。 build_ros2.shがエラーを要求しない場合、成功したコンパイルが示されます。 ただし、ビルドルートSDK環境内で特定のパッケージをコンパイルまたは実行することはできません。例えば、rvizはX11/desktopに依存しています。 この機能が必要な場合は、Buildroot ではなく Ubuntu のアームイメージを直接使用してください。UI に依存して表示します。 特定のパッケージのコンパイルを除外するには、対応するsrcパスにCOLCON_IGNOREファイルを作成します。 例えば、src/ros/ros_tutorials/turtlesim/COLCON_IGNORE に触れて下さい。

### 結果のfastrtps TRY_RUNのプロンプト: {#results-fastrtps-try_run-prompt}

速いrtps TRY_RUN のプロンプト:

```text
--- stderr: fastrtps
CMake Error: TRY_RUN() invoked in cross-compiling mode, please set the following
cache variables appropriately:
   SM_RUN_RESULT (advanced)
   SM_RUN_RESULT__TRYRUN_OUTPUT (advanced)
For details see /buildroot/build/ros/fastrtps/TryRunResults.cmake
```

ボードにアプリケーションを置き、それを実行し、指示に従って結果を記入してください指示に従う必要があります。 たとえば:

```text
root@rk3562-buildroot:/# /tmp/cmTC_4f573-SM_RUN_RESULT
PTHREAD_RWLOCK_PREFER_READER_NP

# 根据上述执⾏结果，在docker中填⼊结果：
cat /buildroot/build/ros/fastrtps/TryRunResults.cmake
....
set( SM_RUN_RESULT
     "0"
     CACHE STRING "PTHREAD_RWLOCK_PREFER_READER_NP" FORCE)

set( SM_RUN_RESULT__TRYRUN_OUTPUT
     "0"
     CACHE STRING "PTHREAD_RWLOCK_PREFER_READER_NP" FORCE)
```

rosbag2_cpp TRY_RUNのプロンプト:

```text
--- stderr: rosbag2_cpp
CMake Error: TRY_RUN() invoked in cross-compiling mode, please set the following
cache variables appropriately:
   HAVE_SANITIZERS_EXITCODE (advanced)
   HAVE_SANITIZERS_EXITCODE__TRYRUN_OUTPUT (advanced)
For details see /buildroot/build/ros/rosbag2_cpp/TryRunResults.cmake
```

上記と同様に、ボードにアプリケーションを置き、それを実行するための指示に従う必要があります。指示に従って結果を記入してください。 たとえば:

```text
  set( HAVE_SANITIZERS_EXITCODE
       "127"
       CACHE STRING "error while loading shared libraries: liblsan.so.0: cannot open shared object file: No such file or directory" FORCE)

  set( HAVE_SANITIZERS_EXITCODE__TRYRUN_OUTPUT
       "127"
       CACHE STRING "error while loading shared libraries: liblsan.so.0: cannot open shared object file: No such file or directory" FORCE)
```

### 5.2 ROS2パッケージおよび適用を別に造ります {#52-build-a-ros2-package-and-application-separately}

ビルドパラメーター --packages-select を使う <pacage_name> パッケージを別々に構築する。 詳細は、cocon build --help を参照してください。

## 6. .. パッケージの根本および操業ROS2 {#6-package-rootfs-and-run-ros2}

上記のROS2コンパイルを終了すると、ビルドルートのsdkを入力し、rootfを再パッケージします。 /opt/rosディレクトリにROS2をインストールします。

```text
cd /data/linux-sdk/rk3562
./build.sh rootfs   # 重新打包rootfs.img
```

rootfs.imgを書き込みした後、rk3562 EVBボードに入り、Hello World Demoを実行します。

```text
# cd /opt/ros/
# export COLCON_CURRENT_PREFIX=/opt/ros
# export ROS_HOME=/userdata/
# source ./local_setup.sh
# ros2 pkg list
# ros2 pkg executables

# ros2 run demo_nodes_cpp listener &
# ros2 run demo_nodes_cpp talker
[INFO] [1501839280.834017748] [talker]: Publishing: 'Hello World: 1'
[INFO] [1501839280.839280957] [listener]: I heard: [Hello World: 1]
[INFO] [1501839281.831636015] [talker]: Publishing: 'Hello World: 2'
[INFO] [1501839281.835092640] [listener]: I heard: [Hello World: 2]
[INFO] [1501839282.831618532] [talker]: Publishing: 'Hello World: 3'
[INFO] [1501839282.835336782] [listener]: I heard: [Hello World: 3]

# ros2 run demo_nodes_py listener &
# ros2 run demo_nodes_py talker
```

## 7. . 固定されていることを持っている一般的なコンパイルバグ {#7-common-compilation-bugs-that-have-been-fixed}

### 7.1 コンパイルホストの不十分な記憶 {#71-insufficient-memory-of-compilation-host}

zram のようなスワップスペースを有効化できます。

```text
sudo -i su
# modprobe zram
# echo 12G > /sys/block/zram0/disksize
# echo 6G > /sys/block/zram0/mem_limit
# mkswap /dev/zram0
# swapon  /dev/zram0
# free -h
              total        used        free      shared  buff/cache   available
Mem:           14Gi       3.9Gi       5.5Gi        27Mi       5.4Gi        10Gi
Swap:          11Gi       2.7Gi       9.3Gi
```

### 7.2 ボード上で実行したときには、GLIBCXX_3.4.30' が検出されないことを報告 {#72-reports-glibcxx_3430-not-found-when-running-on-the-board}

```text
root@rk3562-buildroot:/opt/ros-foxy# ros2 run demo_nodes_cpp talker
/opt/ros-foxy/lib/demo_nodes_cpp/talker: /lib/libstdc++.so.6: version
`GLIBCXX_3.4.30' not found (required by /opt/ros-foxy/lib/librclcpp.so)
/opt/ros-foxy/lib/demo_nodes_cpp/talker: /lib/libstdc++.so.6: version
`GLIBCXX_3.4.30' not found (required by /opt/ros-foxy/lib/libspdlog.so.1)
```

RK Linux SDK とツールチェーンバージョンのバージョンが多数更新されているため、RK Linux SDK のクロスツールを使用して、Rootfs をコンパイルして ROS2 をコンパイルする必要があります。

### 7.3 コンパイル結果にx86_64ダイナミックライブラリがあります {#73-there-is-x86_64-dynamic-library-in-the-compilation-result}

```text
ls /opt/ros/lib/python3.10/site-packages/rclpy/_rclpy_pybind11.cpython-310-x86_64-linux-gnu.so
```

実際には、相互コンパイル環境でpybind11といくつかの既知の問題があります。 pythonはHOST側で実行可能ファイルです。そのため、以下のようなHOST側に基づいて一連のパラメーターも生成されます。

```text
PYTHON_MODULE_EXTENSION:INTERNAL=.cpython-310-x86_64-linux-gnu.so
```

pybind11/tools/FindpythonLibsNew.cmake の新しいコードでは、クロスコンパイルの場合、手動で Python パラメータを追加できるのが推奨されます。 これを基本に、

1. pybind11をsrc/ros2/pybind11_vendorで変更してv2.10.2にアップグレード

2. と、pybind11_verdor/CMakeLists.txt で次の2つのパラメータを設定して、詳細な PYTHON_MODULE_EXTENSION を指定してください。

```text
     list(APPEND extra_cmake_args "-DPYBIND11_PYTHONLIBS_OVERWRITE=OFF")
     list(APPEND extra_cmake_args "-DPYTHON_MODULE_EXTENSION=.cpython-310-aarch64-linux-gnu.so")
```

3. クロスコンパイルで.mixin, 宣言する必要があります:

```text
- "-DPYBIND11_PYTHONLIBS_OVERWRITE=OFF"
- "-DPYTHON_MODULE_EXTENSION=.cpython-310-aarch64-linux-gnu.so"
```

上記の修正後、rclpyがコンパイルされたとき、CMakeCache.txtで取得したPYTHON_MODULE_EXTENSIONは「x86_64」と指摘したが、2回目のコンパイル時に予想されるaarch64に修正された。 理由は:

1. pybind11/tools/pybind11NewTools.cmakeでは、PYBIND11_PYTHON_EXECUTABLE_LASTが設定されていない場合、またはその値が変更された場合には、PYTHON_MODULE_EXTENSIONは直接クリアされます

```text
    76 if(NOT ${_Python}_EXECUTABLE STREQUAL PYBIND11_PYTHON_EXECUTABLE_LAST)
    77   # Detect changes to the Python version/binary in subsequent CMake runs, and refresh config if needed
    78   unset(PYTHON_IS_DEBUG CACHE)
    79   unset(PYTHON_MODULE_EXTENSION CACHE)
    80   set(PYBIND11_PYTHON_EXECUTABLE_LAST
    81       "${${_Python}_EXECUTABLE}"
    82       CACHE INTERNAL "Python executable during the last CMake run")
    83 endif()
```

2. pybind11 の課題 #236 に類似したケースがあります。

3. ソリューション:pybind11 を修正: PYBIND11_PYTHONLIBS_OVERWRITE = "OFF" の場合、上記のパラメータはリセットされません。

```text
   commit f7f1f2a927dd785d109833e411325de4c248719f (HEAD -> v2.10.2-fix)
   Author: cross-build for rk-linux-sdk <cross-build@rk-linux-sdk.com>
   Date:   Fri Sep 22 08:24:58 2023 +0000

       Do not override the PYTHON_MODULE_EXTENSION if cross building

       As suggested in tools/FindPythonLibsNew.cmake,
PYBIND11_PYTHONLIBS_OVERWRITE is a flag to indicate that we set python variables
manually when cross building.

       In this case, do not override variables if PYBIND11_PYTHON_EXECUTABLE_LAST
changed or is empty.

   diff --git a/tools/pybind11NewTools.cmake b/tools/pybind11NewTools.cmake
   index 7d7424a7..91980dad 100644
   --- a/tools/pybind11NewTools.cmake
   +++ b/tools/pybind11NewTools.cmake
   @@ -73,7 +73,7 @@ if(NOT DEFINED ${_Python}_EXECUTABLE)

    endif()

   -if(NOT ${_Python}_EXECUTABLE STREQUAL PYBIND11_PYTHON_EXECUTABLE_LAST)
   +if(NOT ${_Python}_EXECUTABLE STREQUAL PYBIND11_PYTHON_EXECUTABLE_LAST AND NOT PYBIND11_PYTHONLIBS_OVERWRITE STREQUAL "OFF")
      # Detect changes to the Python version/binary in subsequent CMake runs, and refresh config if needed
      unset(PYTHON_IS_DEBUG CACHE)
      unset(PYTHON_MODULE_EXTENSION CACHE)
```

### 7.4 google_benchmarkプロジェクトは、制限ヘッダーファイル欠損を犯しています {#74-the-google_benchmark-project-is-missing-the-limits-header-file}

foxy をコンパイルすると、次のエラーが報告されます。

```text
In file included from /buildroot/build/ros/google_benchmark_vendor/benchmark-1.5.2-prefix/src/benchmark-1.5.2/src/benchmark_register.cc:15:
/buildroot/build/ros/google_benchmark_vendor/benchmark-1.5.2-prefix/src/benchmark-1.5.2/src/benchmark_register.h: In function ‘typename
std::vector<T>::iterator benchmark::internal::AddPowers(std::vector<T>*, T, T,
int)’:
/buildroot/build/ros/google_benchmark_vendor/benchmark-1.5.2-prefix/src/benchmark-1.5.2/src/benchmark_register.h:22:30: error:
‘numeric_limits’ is not a member of ‘std’
   22 |   static const T kmax = std::numeric_limits<T>::max();
      |                              ^~~~~~~~~~~~~~
```

理由は、ヘッダーファイルが見つかりません。

```text
/buildroot/build/ros/google_benchmark_vendor/benchmark-1.5.2-prefix/src/benchmark-1.5.2/src/benchmark_register.h

#include <limits>
```

この修正は、ROS2の新バージョンで修正されました。パッチパッケージも含まれています

### 7.5 _FORTIFY_SOURCE は Linux SDK Tool Chain で定義されています。 {#75-_fortify_source-is-defined-in-the-linux-sdk-tool-chain}

```text
--- stderr: mimick_vendor
Cloning into 'mimick-f171450b5ebaa3d2538c762a059dfc6ab7a01039'...
fatal: unable to access 'https://github.com/ros2/Mimick.git/': gnutls_handshake()
failed: Error in the pull function.
Cloning into 'mimick-f171450b5ebaa3d2538c762a059dfc6ab7a01039'...
HEAD is now at f171450 Add armv7l as a 32-bit ARM architecture. (#16)
In file included from /opt/aarch64-buildroot-linux-gnu_sdk-buildroot/aarch64-buildroot-linux-gnu/sysroot/usr/include/errno.h:25,
                 from /buildroot/build/ros/mimick_vendor/mimick-f171450b5ebaa3d2538c762a059dfc6ab7a01039-prefix/src/mimick-f171450b5ebaa3d2538c762a059dfc6ab7a01039/include/mimick/mock.h:27,
                 from /buildroot/build/ros/mimick_vendor/mimick-f171450b5ebaa3d2538c762a059dfc6ab7a01039-prefix/src/mimick-f171450b5ebaa3d2538c762a059dfc6ab7a01039/include/mimick/mimick.h:401,
                 from /buildroot/build/ros/mimick_vendor/mimick-f171450b5ebaa3d2538c762a059dfc6ab7a01039-prefix/src/mimick-f171450b5ebaa3d2538c762a059dfc6ab7a01039/sample/strdup/test.c:1:
/opt/aarch64-buildroot-linux-gnu_sdk-buildroot/aarch64-buildroot-linux-gnu/sysroot/usr/include/features.h:412:4: error: #warning _FORTIFY_SOURCE
requires compiling with optimization (-O) [-Werror=cpp]
  412 | #  warning _FORTIFY_SOURCE requires compiling with optimization (-O)
      |    ^~~~~~~
cc1: all warnings being treated as errors
make[5]: *** [sample/strdup/CMakeFiles/strdup_test.dir/build.make:63:
sample/strdup/CMakeFiles/strdup_test.dir/test.c.o] Error 1
make[4]: *** [CMakeFiles/Makefile2:302:
sample/strdup/CMakeFiles/strdup_test.dir/all] Error 2
make[4]: *** Waiting for unfinished jobs....
In file included from /opt/aarch64-buildroot-linux-gnu_sdk-buildroot/aarch64-buildroot-linux-gnu/sysroot/usr/include/errno.h:25,
                 from /buildroot/build/ros/mimick_vendor/mimick-f171450b5ebaa3d2538c762a059dfc6ab7a01039-prefix/src/mimick-f171450b5ebaa3d2538c762a059dfc6ab7a01039/include/mimick/mock.h:27,
                 from /buildroot/build/ros/mimick_vendor/mimick-f171450b5ebaa3d2538c762a059dfc6ab7a01039-prefix/src/mimick-f171450b5ebaa3d2538c762a059dfc6ab7a01039/include/mimick/mimick.h:401,
                 from /buildroot/build/ros/mimick_vendor/mimick-f171450b5ebaa3d2538c762a059dfc6ab7a01039-prefix/src/mimick-f171450b5ebaa3d2538c762a059dfc6ab7a01039/test/test.c:1:
/opt/aarch64-buildroot-linux-gnu_sdk-buildroot/aarch64-buildroot-linux-gnu/sysroot/usr/include/features.h:412:4: error: #warning _FORTIFY_SOURCE
requires compiling with optimization (-O) [-Werror=cpp]
  412 | #  warning _FORTIFY_SOURCE requires compiling with optimization (-O)
      |    ^~~~~~~
cc1: all warnings being treated as errors
```

エラーは -DCMAKE_TOOLCHAIN_FILE="/opt/aarch64-buildroot-linux-gnu_sdk-buildroot/share/buildroot/toolchainfile.cmake" のクロスツールチェーンが指定され、cmake は _FORTIFY_SOURCE CMAKE_TOOLCHAIN_FILE をそのまま残したり、 _FORTIFY_SOURCE を削除したりすることができます。

### 7.6 CMakeでexlibConfig.cmakeが見つからない場合 {#76-cannot-find-exlibconfigcmake-in-cmake}

ライブラリが発見できないament_cmake_vendor_packageレポートをコンパイルするが、実際には、正しく exlib ライブラリが指定されます。

```text
root@db4be0cd3eca:/buildroot/build/ros/ament_cmake_vendor_package/test# make
[ 33%] Built target exlib_bad
[ 66%] Built target exlib_good
[ 71%] Performing configure step for 'depender'
loading initial cache file
/buildroot/build/ros/ament_cmake_vendor_package/test/depender-config.cmake
CMake Error at CMakeLists.txt:4 (find_package):
  By not providing "Findexlib.cmake" in CMAKE_MODULE_PATH this project has
  asked CMake to find a package configuration file provided by "exlib", but
  CMake did not find one.

  Could not find a package configuration file provided by "exlib" with any of
  the following names:

    exlibConfig.cmake
    exlib-config.cmake

  Add the installation prefix of "exlib" to CMAKE_PREFIX_PATH or set
  "exlib_DIR" to a directory containing one of the above files.  If "exlib"
  provides a separate development package or SDK, be sure it has been
  installed.

# strace make  可以看到：
[pid 458018] newfstatat(AT_FDCWD, "/opt/aarch64-buildroot-linux-gnu_sdk-buildroot/aarch64-buildroot-linux-gnu/sysroot/buildroot/build/ros/ament_cmake_vendor_package/test/exlib_bad-prefix/install", 0x7ffca495cf50, 0) = -1 ENOENT (No such file or directory)

# ：
# grep CMAKE_PREFIX_PATH depender-config.cmake
set(CMAKE_PREFIX_PATH [=[/buildroot/build/ros/ament_cmake_vendor_package/test/exlib_bad-prefix/install;/buildroot/build/ros/ament_cmake_vendor_package/test/exlib_good-prefix/install;/buildroot/build/ros/ament_cmake_vendor_package/test/depender-prefix/install]=] CACHE INTERNAL "")

它去找了Toolchain⽬录下的sysroot/$CMAKE_PREFIX_PATH，所以找不到。
```

CMAKE_PREFIX_PATHの設定は正しいとおり、 strace make による exlib ライブラリを含むパスです。実際にツールチェーンで見つかったパスが間違っていると確認できます。 /opt/aarch64-buildroot-linux-gnu_sdk-buildroot/aarch64-buildroot-linux-gnu/sysroot/ が追加されます。 理由: パラメータ --cmake-args -DCMAKE_TOOLCHAIN_FILE="/opt/aarch64- ビルドroot-linux-gnu_sdk-buildroot/share/buildroot/toolchainfile.cmake" は、coconコマンドで指定されます。 この設定は、エクスポート環境変数とミミックスで設定されたコンパイルツールチェーンとは異なり、この問題につながる。

### 7.7 pkg-config が見つかりません {#77-pkg-config-is-not-found}

```text
Starting >>> tracetools
--- stderr: tracetools
CMake Error at /usr/share/cmake-3.22/Modules/FindPackageHandleStandardArgs.cmake:230(message):
  Could NOT find PkgConfig (missing: PKG_CONFIG_EXECUTABLE)
      Reason given by package: The command
      "/usr/bin/pkg-config" --version
      failed with output:
      stderr:
        /usr/bin/pkg-config: symbol lookup error: /usr/bin/pkg-config: undefined
symbol: pkgconf_cross_personality_deinit
      result:
  127
Call Stack (most recent call first):
  /usr/share/cmake-3.22/Modules/FindPackageHandleStandardArgs.cmake:594
(_FPHSA_FAILURE_MESSAGE)
  /usr/share/cmake-3.22/Modules/FindPkgConfig.cmake:99
(find_package_handle_standard_args)
  CMakeLists.txt:35 (find_package)
```

まず、pkgconf(pkg-config ではなく)はドッカーにインストールされ、cmakeでpkg_check_modules()で使用されます。 Linux SDK で pkgconf もコンパイルすると、ホスト-pkgconf もコンパイルされます。 ドッカーのpkgconfバージョンとは異なるため、pkgconf.so動的ライブラリを検索するときは、ビルドルートでコンパイルされたホストpkgconf.soが見つかったので、失敗します。

### 7.8 PKG_CONFIG_PATH 設定する必要がある {#78-pkg_config_path-needs-to-be-set}

src/ros2/ros2_tracing/tracetools/をコンパイルするとき、CMakeLists.txtで指定します。

```text
pkg_check_modules(LTTNG REQUIRED lttng-ust)
```

コンパイルエラー:

```text
Starting >>> tracetools
--- stderr: tracetools
CMake Error at /usr/share/cmake-3.22/Modules/FindPkgConfig.cmake:611 (message):
  A required package was not found
Call Stack (most recent call first):
  /usr/share/cmake-3.22/Modules/FindPkgConfig.cmake:833
(_pkg_check_modules_internal)
  CMakeLists.txt:36 (pkg_check_modules)
```

strace -f を使用してログをキャプチャします。, Linux SDK の sysroot 内で検索が起こらないことが判明しました。, エラーが発生しました。. 環境変数は、PKG_CONFIG_PATH=/buildroot/host/aarch64-buildroot-linux-gnu/sysroot/usr/lib/pkgconfigをエクスポートする必要があります。別のケースでは、pkg-config は、対象の代わりに Docker 内の lttng を見つけ、次のエラーが発生します。

```text
Starting >>> tracetools
--- stderr: tracetools
/usr/lib/gcc-cross/aarch64-linux-gnu/11/../../../../aarch64-linux-gnu/bin/ld:
cannot find -llttng-ust-common: No such file or directory
collect2: error: ld returned 1 exit status
gmake[2]: *** [CMakeFiles/tracetools.dir/build.make:129: libtracetools.so] Error
1
gmake[1]: *** [CMakeFiles/Makefile2:161: CMakeFiles/tracetools.dir/all] Error 2
gmake[1]: *** Waiting for unfinished jobs....
gmake: *** [Makefile:146: all] Error 2
---
Failed   <<< tracetools [4.72s, exited with code 2]
```

Docker内の検出されたlttng は Buildroot の 1 つから異なるバージョンを持っているので、旧 ttng-ust.pc の宣言は lttng-ust-common へのリンクが必要です。 しかし、ビルドルートではlttng-ust-common ライブラリは欠落しています。 同様に、環境変数は設定する必要があります。 PKG_CONFIG_PATH=/buildroot/host/aarch64-buildroot-linux-gnu/sysroot/usr/lib/pkgconfig をエクスポートします。 このパラメータはコンパイルスクリプトで既に指定されています。 Dockerにlttngパッケージをインストールする必要はありません。

### 7.9 CMAKE_INCLUDE_PATHの設定が必要です {#79-setting-cmake_include_path-is-required}

```text
Starting >>> orocos_kdl_vendor
--- stderr: orocos_kdl_vendor
Cloning into 'orocos_kdl-507de66'...
done.
HEAD is now at 507de66 Fix CMake warning on Windows (#392)
Submodule 'python_orocos_kdl/pybind11' (https://github.com/pybind/pybind11.git)
registered for path 'python_orocos_kdl/pybind11'
Cloning into '/buildroot/build/ros/orocos_kdl_vendor/orocos_kdl-507de66-prefix/src/orocos_kdl-507de66/python_orocos_kdl/pybind11'...
CMake Error: The following variables are used in this project, but they are set
to NOTFOUND.
Please set them or make sure they are set and tested correctly in the CMake
files:
EIGEN3_INCLUDE_DIR (ADVANCED)
```

Linux SDK コンパイルプロセス中に生成されたファイルパスは、別途指定する必要があるため、以下に示すように、cmake はそれらを見つけることができません。

```text
export CMAKE_INCLUDE_PATH='/buildroot/host/aarch64-buildroot-linux-gnu/sysroot/usr/include/'
```

このパラメータはコンパイルスクリプトで指定されています

### 7.10 安全ヘッダー/十字コンパイルで使用される Library {#710-unsafe-headerlibrary-used-in-cross-compilation}

```text
--- stderr: action_msgs
aarch64-buildroot-linux-gnu-gcc: WARNING: unsafe header/library path used in
cross-compilation: '-isystem' '/usr/local/lib/python3.10/dist-packages/numpy/core/include'
```

相互コンパイル中に、Python はホストの /usr/bin/python を使用します。 numpy/numpyconfig.hが見つからない場合、対象ボードのパスを正確に取得できないincludeディレクトリを取得する次の方法:

```text
# Check if numpy is in the include path
find_file(_numpy_h numpy/numpyconfig.h
  PATHS ${PythonExtra_INCLUDE_DIRS}
)

if(APPLE OR WIN32 OR NOT _numpy_h)
  # add include directory for numpy headers
  set(_python_code
    "import numpy"
    "print(numpy.get_include())"
  )
```

検索パスがPythonExtra_INCLUDE_DIRSで定義されていることを明らかにした後、pybind11のパラメータを見つけることの定義はPYTHON_INCLUDE_DIRです。 相互コンパイルなので、cross_compile.mimixファイルで事前設定ができます。 このパラメータはコンパイルスクリプトと複数のディレクトリに既に指定されています。

## 8. . 改善のためのエリア {#8-areas-for-improvement}

### 8.1 不要なインストールファイル削除 {#81-removal-of-unnecessary-installation-files}

例えば、cmake、ヘッダファイル、静的ライブラリなど、sysrootディレクトリにインストールできます。

### 8.2 Linux SDK の arm32-bit の rootfs はサポートしていません ROS2 のコンパイル {#82-the-arm32-bit-rootfs-in-the-linux-sdk-does-not-yet-support-ros2-compilation}

## 9. . 参照インデックス {#9-reference-index}

1. https://docs.ros.org/en/foxy/Guides/Cross-compilation.html

2. https://github.com/ros-tooling/cross_compile.git

3. https://docs.ros.org/en/foxy/Releases.html

{% endraw %}
