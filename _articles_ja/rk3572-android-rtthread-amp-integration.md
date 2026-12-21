---
title: RK3572アンドロイドとRTスレッドAMP:リソース、ファームウェアの統合と受け入れ
description: RK3572 AP/MCUの組合せ、共有記憶、RPMsg、GPIOの所有権への工学ガイド、一致イメージおよび段階された検証。
excerpt: RK3572 AP/MCUの組合せ、共有記憶、RPMsg、GPIOの所有権への工学ガイド、一致イメージおよび段階された検証。
translation_key: rk3572-android-rtthread-amp-integration
slug: rk3572-android-rtthread-amp-integration
lang: ja
date: '2026-11-17'
author: ArmSoM
category: linux
products: []
reference_products: []
tags:
- RK3572
- アンドロイド
- RTスレッド
- AMP
- RPMsg
- ArmSoM
content_type: platform-reference
evidence_label: プラットフォームの参照
image: /assets/engineering-guides-20261117/rk3572-amp-en.webp
social_image: /assets/engineering-guides-20261117/rk3572-amp-en.webp
social_image_alt: 'RK3572 AMP: 起動前のリソースを割り当てる'
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

** リソースの所有権は、RT-Thread をコンパイルするだけではなく、最初の RK3572 AMP タスクです。** Android および補助ファームウェアは、選択した制御作業を別のコアに割り当てながら、設計が UI と Android 上でネットワークを残すことができる前にメモリ、周辺機器、中断、エントリ ポイントに同意する必要があります。

このArmSoMの評価ガイドは、付属の**RK3572 EVB1、Android 16およびLinux 6.12**プロジェクトレコードを使用します。 ArmSoM RK3572製品には検証済みの画像チュートリアルではありません。 アドレス、パス、構成は、その例のベースラインに属します。 回復指示中にスクリーンショットが終了します。 欠落した手順は再構築されていません。

![RK3572 AMP: 起動前のリソースを割り当てる](/assets/engineering-guides-20261117/rk3572-amp-en.svg)

## 1. . 4つの組み合わせの1つを選択します。 {#1-select-one-of-four-combinations}

| 組み合わせ | 補助リソース | ファームウェア | アンドロイドの要件 |
| --- | --- | --- | --- |
| 1 | ツイート CPU3 | RockchipHAL | Linux SMP の所有権からそのコアを削除 |
| 2 | ツイート CPU3 | RTスレッド | APアーキテクチャとエントリのマッチング |
| 3 | RISC-V MCUの特長 | RockchipHAL | APコアは、Androidで残っています。 周辺機器を別々に割り当てます |
| 4 | RISC-V MCUの特長 | RTスレッド | このガイドの主なパス;独立してファームウェアをビルド |

どちらも`amp.img`という名称で、APとMCUの画像は変更できません。 AP出力は`rk3572-64/Image/amp.img`です。MCU出力は`rk3572-mcu/Image/amp.img`です。 U-BootのAP起動とMCUスタンドアロンパスも異なります。

RPMsgは、共有リソースの自動保護ではなく、インタープロセッサのメッセージングを提供します。 Linux のドキュメントでは、リモートプロセッサが物理メモリと周辺機器にアクセスできるので、チャンネルやメッセージアクセス制限が重要であることに注意してください。 [Linux RPMsg](https://docs.kernel.org/staging/rpmsg.html)

## 2. . ピンリポジトリ、ツールチェーン、ビルドスコープ {#2-pin-repositories-toolchain-and-build-scope}

`u-boot`、`rkbin`、`kernel-6.12`、`device/rockchip`、`rt-thread-rk3572`のマッチングリリースを使用してください。 Androidの`build.sh`はRTスレッドビルダーではありません。補助ファームウェアは別々に構築されます。

下のMCUパスでは、ツールチェーンの場所を実際の絶対パスに置き換えて、SDKで必要なコンパイラバージョンを確認します。

```bash
cd rt-thread-rk3572/bsp/rockchip/rk3572-mcu
export RTT_EXEC_PATH=/absolute/path/to/riscv-toolchain/bin
test -x "$RTT_EXEC_PATH/riscv64-unknown-elf-gcc"
scons --menuconfig
scons -j8
./mkimage.sh
```

`RT_USING_RPMSG_LITE` はメッセージングスタックを有効にします。 コマンドは`RT_USING_COMMON_TEST`とGPIO/WDTのオプションに依存する場合があります。 `.config`、`rtconfig.h`および実際の出力の一貫した保って下さい。 例 `mkimage.sh` は、`rtt.bin` を FIT フォーマット `Image/amp.img` にラップし、MCU のロードアドレス `0x45000000` で、他の BSP ではデフォルトではありません。

## 3. . 両サイドは、予約メモリに合意する必要があります {#3-both-sides-must-agree-on-reserved-memory}

任意のボード上の直接再利用ではなく、比較のために提供されるソースプロジェクトの割り当てです。

| 地域 | ベース | 宿泊予約 |
| --- | --- | --- |
| mcu_reserved | 0x45000000 | 2 みB |
| amp_shmem_reserved | 0x45200000 | 2 みB |
| rpmsg_reserved | 0x45400000 | 2 みB |
| rpmsg_dma_reserved | 0x45600000 | 2 みB |
| amp_reserved | 0x45800000 | 32 ミリブ |
| amp_uart_reserved | 0x47800000 | 128 キロバイト |

`amp_reserved`の排他的な端は、重複することなく、次の領域に隣接する`0x47800000`です。 ソースAP CPU3エントリーは、MCUエントリとは異なる`0x46400000`です。

RPMsg の例は、`0x20000` バイトのvring領域のみをマップし、`memory-region` を介して別の DMA プールを参照します。 予約サイズ、マップされたサイズ、ペイロード容量は異なるコンセプトです。

```dts
rpmsg: rpmsg@45400000 {
    compatible = "rockchip,rpmsg";
    mbox-names = "rpmsg-rx", "rpmsg-tx";
    mboxes = <&mailbox0 0 &mailbox3 0>;
    rockchip,vdev-nums = <1>;
    rockchip,link-id = <0x03>;
    reg = <0x0 0x45400000 0x0 0x20000>;
    memory-region = <&rpmsg_dma_reserved>;
    status = "okay";
};
```

`rockchip,link-id`、メールボックス、リモートrpmsgライト設定にアドレスを合わせます。 `0x03`は、チャンネル名から推測するものではありません。 結合されたデバイスツリーとリンカスクリプトを調べます。両方の側面は異なるメモリを使用して正常にコンパイルできます。

## 4. . Androidカーネルとボードの設定 {#4-android-kernel-and-board-configuration}

ソースは非GKIベースラインを使用します。 これにより、すべてのAMPプラットフォームがGKIを無効にしなければならないこと、ターゲットSDKの対応した組み合わせを最初に確認してはならないというわけではありません。

```makefile
BOARD_BUILD_GKI := false
PRODUCT_KERNEL_CONFIG += rockchip_amp.config
BOARD_WITH_SPECIAL_PARTITIONS += amp:4M
```

カーネルの設定例:

```text
CONFIG_ROCKCHIP_AMP=y
CONFIG_MAILBOX=y
CONFIG_ROCKCHIP_MBOX=y
CONFIG_RPMSG=y
CONFIG_RPMSG_VIRTIO=y
CONFIG_RPMSG_NS=y
CONFIG_RPMSG_ROCKCHIP_MBOX=y
CONFIG_RPMSG_TTY=y
CONFIG_VIRTIO=y
```

ソースは、`rk3572-android.dtsi`の後に`rk3572-amp.dtsi`が含まれています。 AP CPU3 の組み合わせだけで、対応する CPU ノードが無効になります。

```dts
&cpu_l3 {
    status = "disabled";
};
```

MCUの組み合わせに必然的に変更を加えることは適用しません。 `nproc`は、オンライン状態やプロセスの親和性を反映し、所有権の証拠をスタンドアローンすることはできません。最終的なDTS、CPUオンラインリスト、およびブートログを関連付けます。

## 5. .. 周辺機器の割り当て、割込み、GPIO {#5-assign-peripherals-interrupts-and-gpio}

周辺機器がリモートコアに移動すると、Linuxノード、クロック、リセット、ピンクセル、DMA を調べ、一緒に中断します。 1つのドライバノードが自動的にすべてのリソースを解放しない無効にします。

ソースコードブランチの`amp-irqs`は、グローバルGIC割込みIDを使用します。 DTS は SPI に明示的にタイプされた割り込みのため、一度に結合の `+32` 変換を正確に適用します。 これは、動的に割り当てられたLinux仮想IRQではありません。 `/proc/interrupts`の左手番号を直接コピーしないでください。

GPIO 所有権は、任意の個々のピンではなく、バンク/出力の粒度で動作する可能性があります。 ソースの著者は、MCU初期化がGPIOバンクをとり、割込み取得を延期する提案後にAndroidタッチ障害を報告します。 パッチが完全に供給されていないため、**スクリーンショットのフラグメントは検証済みのユニバーサルドライバーの修正として提示されません**。 バンクのすべてのLinuxおよびMCUのユーザーを在庫し、ドライバーの実際の共有および所有権の規則を点検して下さい。

## 6. .. 再現可能なビルドの補助ファームウェア部分を作る {#6-make-auxiliary-firmware-part-of-a-reproducible-build}

ソースAndroidビルドエントリは、以下に表示されます。 スクリプトでオプションの意味と出力ディレクトリを最初に確認します。

```bash
./build.sh -ACKUu
ls -lh rockdev/Image-rk3572_a16/
sha256sum rockdev/Image-rk3572_a16/amp.img
```

| 出力 | インタビュー |
| --- | --- |
| `boot.img` | カーネル、DTS、AMP、およびRPMsgは、選択した組み合わせにマッチします |
| `uboot.img` | 正しいファームウェアの種類とロードパス |
| `amp.img` | 建築・FITメタデータ・入出典・共有記憶契約 |
| `parameter.txt` | 仕切りサイズ、レイアウト、実際の包装ルール |
| `update.img` | 必要な画像の正しいバージョンが含まれている |

`rockdev`をパッケージ化すれば、`amp.img`のワンタイムマニュアルコピーが次のビルドで消える。 コピーとファイル不足のチェックをビルドに統合し、ハッシュを記録します。 ソースのsnap-if-missingスニペットはデバッグを援助することができますが、生産パッケージは、必要なファームウェアをサイレントに省略してはならない。

## 7. . 事前採用チェックと段階検証 {#7-pre-deployment-checks-and-staged-validation}

これらのクエリはパーティションを記述しません。 ログアクセスは、開発イメージが必要であり、障害を一切保持します。

```bash
adb shell cat /sys/devices/system/cpu/online
adb shell ls -l /dev/ttyRPMSG0
adb shell dmesg | grep -Ei 'amp|rpmsg|mailbox'
adb shell cat /proc/interrupts
adb shell ls -l /dev/block/by-name/
```

初期展開や変更されたパーティションテーブルでは、ボード、ストレージ、ローダー、署名、レイアウトに対してチェックされた完全なファームウェアを使用します。 データをバックアップし、回復を最初に確立して下さい。 ソースのフルイメージコマンドは、次の;**それはファームウェアを書き込み、診断クエリではありません**。 適切なアップグレードモードで確認された開発デバイスのみに使用します。

```bash
./upgrade_tool uf update.img
```

固定`/dev/block/sda13`またはLBA-writeのレシピはここに供給されず、欠落したSomaromの回復セクションは発明されていません。 パーティションは、それらの仮定を無効にします。 `amp`単独で更新しても、変更されていないレイアウト、互換性のある画像、回復パスが必要です。

順番で検証: U-Bootはリモートイメージをロードします。リモートコンソール/ログの作業; RPMsgの名前とエンドポイントが表示されます。小さなメッセージは長さチェックでパスします。アプリケーションが実行されます。タッチ/ネットワーク/ストレージは同時動作します。再起動、電源ロス、中断および回復パス。 たとえば、`/dev/ttyRPMSG0`は、すべての画像の保証ノードではなく、観察ポイントです。

成功するブートは、ハードリアルタイムのパフォーマンスを確立しません。 記録荷重、測定方法、最悪のケースレイテンシーおよび欠陥の回復。 [ArmSoM AMPガイド](/ja/articles/022-rockchip-amp/)は背景コンセプトを説明していますが、他のSOCの設定はRK3572の設定を置き換えません。 [プロジェクトレコードを付属](https://mp.weixin.qq.com/s/LZsdrAUAg8sIBmwEcc1PAw)

## 製品の読み出し {#products-and-further-reading}

RK3588 ベースの [Sige7](https://www.armsom.org/sige7)、 [AIM7](https://www.armsom.org/aim7)、または [LM7](https://www.armsom.org/lm7) でArmSoMの評価を開始します。 または RK3576 ベースの [CM5](https://www.armsom.org/cm5) および [Sige5](https://www.armsom.org/sige5)。 [Sige7](https://docs.armsom.org/armsom-sige7)、[CM5](https://docs.armsom.org/armsom-cm5)、[Sige5](https://docs.armsom.org/armsom-sige5)のドキュメントでインターフェイスと利用可能な画像をチェックします。 これらのリンクは、製品選択をサポートし、ここで説明するすべてのSDKの組み合わせを認証しません。
