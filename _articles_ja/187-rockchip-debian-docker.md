---
title: RockchipDebianドッカークロスコンパイル
description: RockchipDebianドッカークロスコンパイル — V1.2.1
excerpt: RockchipDebianドッカークロスコンパイル
translation_key: 187-rockchip-debian-docker
slug: 187-rockchip-debian-docker
lang: ja
date: '2026-10-24'
author: ArmSoM 編集部 · Rockchip 資料に基づく
category: linux
products: []
tags:
- ArmSoM
- Rockchip
- Linux
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

# RockchipDebianドッカークロスコンパイル

供給された中国および英国のRockchipの源に基づくArmSoMのプラットホームの参照。 実際のボード、SOC、SDK/BSP、カーネル、周辺機器を個別にマッチさせる。これは、ArmSoMボードの全てのサポートを要求しません。 ソース例と測定はArmSoMテストではありません。 コマンドやハードウェアテストは実行されません。

Ubuntu PC 上で Debian のマルチアーキテクチャーデブパッケージを構築します。パッケージテーブルは、歴史あるソースバージョンを保持します。

ソースノート: 元の両方が V1.2.1 です。すべての技術的な章は、スタンドアローンの技術的な図はありません。 中国のプレースホルダーは`<package_dir>`/`<pkg_dev>`です。英語は`<package dir>`/`<package-name>`を、RU/DEと別々に保持します英語を従った。 スペース・コンテイングのプレースホルダーは、実行可能パスではありません。 中国語の例では、`rockchip 。`とフル幅のプロンプトコロンを使用しています。 これらのソース異常は残っていますが、実行可能と主張されていません。 `dpkg-buildpackage`などのレイアウトラップのみが再結合されます。 古いUbuntuのバージョン、パッケージ名、および「latest」は、ソース期間を指します。 コンテナの移植性は、アーキテクチャ、カーネル、デバイスに依存します。

| パッケージ | バージョン | OS |
| --- | --- | --- |
| グラマー2 | 2021.02 | デビアン |
| 用語集 - プラグインベース | 1.14.4/1.18.5 | デビアン |
| gstreamer-rockchipの特長 | 1.14.4 | デビアン |
| libdrm(リブダーム) | 2.4.97/2.4.104 | デビアン |
| libdrm-cursor の使い方 | 1.4.0 | デビアン |
| libmali(リブマリ) | 1.9.0 | デビアン |
| マンップ | 1.5.0 | デビアン |
| libv4l-rkmpp(リブ) | 1.5.0 | デビアン |
| オープンソース | 3.6.1 | デビアン |
| pcmanfmの | 1.2.5 | デビアン |
| rga の | 2.1.0/2.2.0 | デビアン |
| rkisp の | 2.2.0 | デビアン |
| rkaiq(ラカイク) | 5.0 | デビアン |
| サーバ | 1.20.4/1.20.11 | デビアン |
| 無線LANBt | 1.0.0 | デビアン |
| rktoolkit の使い方 | 1.0.0 | デビアン |

## 1. . Rockchipドッカー {#1-rockchip-docker}

Docker は、コンテナを使用してアプリケーションを作成、デプロイ、および実行するのが容易になるように設計されたツールです。 コンテナは、開発者が、ライブラリやその他の依存関係など、必要なすべての部分でアプリケーションをパッケージ化し、1つのパッケージとしてすべてを出荷することができます。 そのため、コンテナのおかげで、開発者は、マシンがコードを書いてテストするために使用される機械と異なることができるかもしれない任意のカスタマイズされた設定に関係なく、アプリケーションが他のLinuxマシン上で実行されることを保証することができます休息することができます。 ちなみに、Dockerは仮想マシンのように少しずつ。 しかし、仮想マシンとは異なり、仮想オペレーティングシステム全体を作成するのではなく、Docker は、アプリケーションが実行中のシステムと同じ Linux カーネルを使用し、ホストコンピューター上で既に実行されていないものだけにアプリケーションを出荷する必要があります。 これにより、重要なパフォーマンスが向上し、アプリケーションのサイズを削減します。 重要なのは、Docker がオープンソースです。 これは、誰もが Docker に貢献し、ボックスから利用できていない追加の機能が必要な場合は、自分のニーズを満たすことができることを意味します。 以下は、Rockchipドッカー:ドッカーRockchipのサイトをご覧ください。

## 2. . OSの要件 {#2-os-requirements}

Dockerをインストールするには、次の64ビットのUbuntuバージョンの1つが必要です。 Jammy 22.04(LTS) Focal 20.04(LTS) Bionic 18.04(LTS) Xenial 16.04(LTS) Trusty 14.04(LTS) Note: dockerfileは、デフォルトでarm64 Socsに使用されます。 arm32 Socs では、cp dockerfile-32 dockerfile が使われています。

### 2.1 Dockerをインストールする {#21-install-docker}

このコマンドを使用して、ubuntu 14.04 の Docker(docker.io と置換します) の最新バージョンをインストールします。

```text
sudo apt-get install docker qemu-user-static binfmt-support
```

Docker deamon を起動し、実行します。

```text
sudo service docker start
```

dockerfile で Docker イメージをビルドする:

```text
sudo docker build -t rockchip .
```

Debian のマルチアーチ型のクロスコンパイル環境を含む Docker イメージを "rockchip" で取得します。

### 2.2 アプリケーションの構築 {#22-build-application}

ドッカーシェルを入力してください:

```text
sudo docker run -it -v <package dir>:/home/rk/packages rockchip /bin/bash
```

ビルドを開始: アーム 32 ビット Socs の場合:

```text
cd /home/rk/packages/<package-name>
DEB_BUILD_OPTIONS=nocheck dpkg-buildpackage -rfakeroot -b -d -uc -us -aarmhf
ls ../ | grep *.deb
```

腕 64ビットSocsのため:

```text
cd /home/rk/packages/<package-name>
DEB_BUILD_OPTIONS=nocheck dpkg-buildpackage -rfakeroot -b -d -uc -us -aarm64
ls ../ | grep *.deb
```

### 2.3 画像の変更 {#23-modify-image}

Dockerイメージを変更したい場合は、以下のコマンドでシェルを開きます。

```text
sudo docker run -it rockchip /bin/bash
```

コンテナから退出した後、変更を保存するために、以下のコマンドを使用する必要があります。

```text
sudo docker commit  <container_id> rockchip
```

## 3. . スタッフ {#3-others}

ドッカーの詳細については、以下のリンクを確認してください:https://docs.docker.com

## 4. . 事例紹介 {#4-examples}

libmali-bifrost-g52-g2p0-x11_1.9-1_arm64.debをlibmaliで生成する方法

```text
~/work/docker/docker-rockchip$sudo service docker start
~/work/docker/docker-rockchip$sudo docker build -t rockchip .
~/work/docker/docker-rockchip$sudo docker run -it -v /home/wxt/work:/home/rk/packages rockchip /bin/bash
rk@2888134f9c12:/$ cd /home/rk/packages/docker/libmali
rk@2888134f9c12:~/packages/docker/libmali$ DEB_BUILD_OPTIONS=nocheck dpkg-buildpackage -rfakeroot -b -d -uc -us -aarm64
```

上記の手順は、~/packages/docker/ Rockchip のデブをビルドし、deb パッケージを生成するためのソースコードをアップロードしました。 glmark2 libmali mpp rga rkwifbt gstreamer-rockchip

## ソース参照リンク {#source-reference-links}

[ArmSoM Docs](https://docs.armsom.org/)

[https://github.com/docker/docker](https://github.com/docker/docker)

[https://opensource.com/resources/what-open-source](https://opensource.com/resources/what-open-source)

[https://github.com/Fruit-Pi/docker-rockchip](https://github.com/Fruit-Pi/docker-rockchip)

[https://docs.docker.com/](https://docs.docker.com/)

[https://salsa.debian.org/games-team/glmark2](https://salsa.debian.org/games-team/glmark2)

[https://github.com/Fruit-Pi/libmali](https://github.com/Fruit-Pi/libmali)

[https://github.com/Fruit-Pi/mpp](https://github.com/Fruit-Pi/mpp)

[https://github.com/Fruit-Pi/linux-rga](https://github.com/Fruit-Pi/linux-rga)

[https://github.com/Fruit-Pi/rkwifibt](https://github.com/Fruit-Pi/rkwifibt)

[https://github.com/Fruit-Pi/gstreamer-rockchip](https://github.com/Fruit-Pi/gstreamer-rockchip)

{% endraw %}
