---
title: RK3576 と RK3588 を比較：エッジ Linux 向け ArmSoM ボードの選び方
description: RK3576とRK3588 CPU、メモリ、NPU、ボードインターフェイスを比較します。 Sige5、Sige7、CM5、AIM7またはLM7を選択し、実用的なコマンドでプロトタイプLinuxを検査します。
excerpt: RK3576とRK3588 CPU、メモリ、NPU、ボードインターフェイスを比較します。 Sige5、Sige7、CM5、AIM7またはLM7を選択し、実用的なコマンドでプロトタイプLinuxを検査します。
translation_key: 002-rk3576-vs-rk3588-edge-linux
slug: rk3576-vs-rk3588-edge-linux
lang: ja
date: '2026-10-12'
last_modified_at: '2026-12-01'
author: ArmSoM 編集部
category: migration
content_type: platform-reference
evidence_label: プラットフォームの比較
products:
- Sige5
- Sige7
- CM5
- AIM7
- LM7
tags:
- RK3576
- RK3588
- Linux
- ArmSoM
- Sige5
- Sige7
- CM5
- AIM7
- LM7
keywords: RK3576 対 RK3588、ArmSoM、Sige5、Sige7、CM5、AIM7、LM7、Linux
image: /assets/002-rk3576-vs-rk3588-edge-linux-flow.svg
social_image: /assets/social/002-rk3576-vs-rk3588-edge-linux-en.webp
social_image_alt: RK3576 と RK3588：まずボードの仕様から選ぶ
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

**Sige5 または CM5 のインターフェース、16 GB 以内のメモリ要件、実測したアプリケーション負荷が設計に合う場合は、RK3576 が候補になります。より広いメモリバス、Sige7 の PCIe 3.0 ×4 NVMe 接続とデュアル 2.5GbE、複数処理を同時実行するための CPU/GPU の余裕が必要な場合は、RK3588 を検討してください。**両プラットフォームとも 6 TOPS を公称していますが、その数値だけでは実際のアプリケーションの性能を判断できません。

このガイドでは、チップの仕様を ArmSoM ボード、Linux ソフトウェア、および承認手順に結び付けます。 2026 年 11 月 18 日にチェックされた公開ドキュメントを使用しています。ワークロードの推奨事項はエンジニアリングのガイダンスであり、ArmSoM 比較ベンチマークの結果ではありません。実際の動作モードは、ボードのリビジョン、キャリア、BSP によって異なります。

![RK3576およびArmSoM板およびモジュールのためのRK3588選択の地図](/assets/002-rk3576-vs-rk3588-edge-linux-flow.svg)

## 1. RK3576とRK3588の違いは何ですか? {#1-what-actually-differs-between-rk3576-and-rk3588}

| アイテム | RK3576 | RK3588 | プロジェクトでチェックする内容 |
|---|---|---|---|
| CPU | 4× Cortex-A72 + 4× Cortex-A53 | 4× Cortex-A76 + 4× Cortex-A55 | アプリケーション ロジック、前処理、データベース、コンテナーの CPU 時間 |
| GPU | Mali-G52 MC3 | Mali-G610 MC4 | グラフィックス ドライバー、コンポジター、API サポート、および実際のディスプレイ ワークロード |
| NPU | 2 コア。INT8 の公称性能は 6 TOPS（スパース演算の条件付き） | 3 コア。公称性能は 6 TOPS | モデル変換、サポートされている演算子、精度、コア スケジューリング、およびレイテンシー |
| メモリインターフェース | 2×16ビット、LPDDR4/4X/5;16 GBのアドレス スペースまで | 4×16ビット; LPDDR4/4X/5;32 GBのアドレス スペースまで | 実際にボードに取り付けられたメモリとアプリケーションのピーク使用量 |
| PCIe | PCIe 2.1 リソース (多重化インターフェイスを含む) | PCIe 3.0 と追加の PCIe リソース | 露出レーン、キャリアルーティング、共有 PHY、およびネゴシエートされたリンク速度 |
| メディア | ISP、RGA、ハードウェア コーデック、および複数のディスプレイ インターフェイス | ISP、RGA、ハードウェア コーデック、マルチ ディスプレイ、HDMI RX | コーデック固有の制限、センサー ドライバー、およびサポートされる同時モード |
| NPU ソフトウェア ファミリ | RKNN-Toolkit2 / RKNPU2 | RKNN-Toolkit2 / RKNPU2 | 各ターゲットに互換性のある変換ツール、ランタイム、カーネルドライバー |

チップの情報は、[RK3576 の仕様](https://www.rock-chips.com/a/en/products/RK35_Series/2024/1212/2033.html)、[RK3588 の仕様](https://www.rock-chips.com/a/en/products/RK35_Series/2022/0926/1660.html)、および [RK3576 の解説](/ja/articles/rk3576-datasheet-v10/)と [RK3588 の解説](/ja/articles/rk3588-datasheet-v14/)で扱うデータシートに基づきます。これらは、すべての製品で利用できるコネクターの一覧ではありません。

メモリバスはRK3588でより広いですが、これはアプリケーションスループットの2倍の約束ではありません。 DRAMタイプとクロック、キャッシュ動作、メモリコピー、競合するクライアントはすべて使用可能な帯域幅に影響を与えます。 同様に、CPUコア名は、固定性能の乗数やパワー消費量比較を確立しません。

映像処理では、**デコード、エンコード、ディスプレイ出力**を区別してください。RK3588 の詳細仕様では H.265 と AV1 の上限が異なり、「8K」という表記がすべてのコーデックに当てはまるわけではありません。RK3576 も、古い詳細データシートと新しい概要資料では映像処理の上限の示し方が異なります。複数の文書から最大値だけを組み合わせるのではなく、コーデック、プロファイル、ビット深度、解像度、フレームレートを決め、使用する OS イメージで検証してください。

## 2. Sige5 と Sige7: 使用できるコネクタを比較します。 {#2-sige5-versus-sige7-compare-the-connectors-you-can-use}

SBC プロトタイプの場合、完全な SoC ブロック図よりもボード配線の方がすぐに役に立ちます。現在の [Sige5 マニュアル](https://docs.armsom.org/armsom-sige5) と [Sige7 マニュアル](https://docs.armsom.org/armsom-sige7) には次の区別があります。

| ボードアイテム | ArmSoM Sige5 | ArmSoM Sige7 |
|---|---|---|
| プロセッサー | RK3576 | RK3588 |
| リストされたRAM構成 | 8/16 GB、32ビットLPDDR4X | 8/16/32 GB、64ビットLPDDR4/4X |
| NVMeソケット | M.2キーM、PCIe 2.1×1 | M.2 キー M、PCIe 3.0 ×4 |
| 有線ネットワーク | 2×ギガビットイーサネット | 2× 2.5ギガビットイーサネット |
| カメラコネクタ | 2× 4 レーン MIPI CSI | 2× 4 レーン MIPI CSI |
| ディスプレイインターフェース | HDMI、USB-C DisplayPort、MIPI DSI | HDMI、USB-C DisplayPort、MIPI DSI |
| 基板の設置面積 | 92 × 62 mm | 92 × 62 mm |

PCIe 3.0 ×4 対応 SSD は、別のホストでより低速で狭い接続をネゴシエートできます。宣伝されているデスクトップのパフォーマンスは、Sige5 の ×1 リンクには引き継がれません。どちらのマニュアルでも、M.2 ソケットは NVMe として識別されます。コネクタが似ているという理由だけで M.2 SATA ドライブを購入しないでください。

Sige7 の 2.5GbE ポートの場合、スイッチ、ケーブル、ピアもネゴシエート モードをサポートする必要があります。 2 つのポートが自動的に 2 倍の速度の接続を提供するわけではありません。同様に、2 つの CSI コネクタではカメラの互換性が確立されません。センサー ドライバー、レーン配線、電源レール、クロック、デバイス ツリー、および ISP チューニングを確認してください。

基板寸法が共有されるため、初期のエンクロージャ計画が簡素化されますが、同一の取り付けクリアランス、コネクタ位置、または電気ピンの互換性は確立されません。ケースを再使用する場合は機械図面をご確認ください。

## 3. . 開発ボードからCM5、AIM7、LM7へ {#3-from-a-development-board-to-cm5-aim7-or-lm7}

SBC は、コネクタと周囲の回路の多くをすでに提供しています。コンピューティング モジュールは、その統合の一部をキャリアに移動します。

| 製品 | プラットフォームとフォーマット | 適切な出発点 |
|---|---|---|
| [CM5](https://www.armsom.org/cm5) | RK3576;55の× 40 mmモジュール | 端末、ゲートウェイ、またはビジョン デバイス用のコンパクトなカスタム キャリア |
| [AIM7](https://www.armsom.org/aim7) | RK3588;260ピンSO-DIMMモジュール | 検証済みキャリア上の取り外し可能なコンピューティング モジュール |
| [LM7](https://www.armsom.org/lm7) | RK3588;45の× 50 mm LGAモジュール | 生産キャリアに組み込まれたはんだ付けされたモジュール |

[CM5 の製品資料](https://docs.armsom.org/armsom-cm5)では、V1.3 の LPDDR5 構成と V2.0 の LPDDR4X 構成を区別しています。「RK3576 が LPDDR5 に対応する」ことは、すべての Sige5 や CM5 が LPDDR5 を搭載することを意味しません。注文する SKU とハードウェアのリビジョンを確認してください。

[AIM7](https://docs.armsom.org/armsom-aim7)では、そのピンアウトと検証済みのキャリア構成を確認します。マッチングモジュールの輪郭は、すべてのJetsonキャリアまたはCUDAソフトウェアとの互換性を保証するものではありません。 [LM7](https://docs.armsom.org/armsom-lm7)には、アセンブリ、キャリアシグナルの完全性、電源シーケンシング、および修理戦略が決定されます。 SBCからモジュールへの移行は、新しいデバイスツリーと周辺検証が必要です。

## 4. . 用途全体で選ぶ {#4-select-by-the-whole-application}

### カメラAIと産業検査 {#camera-ai-and-industrial-inspection}

カメラ パイプラインには、キャプチャ、ISP 処理またはデコード、サイズ変更/色変換、推論、後処理が含まれます。カメラ パスとメモリ バジェットがプロトタイプの要件を満たしている場合は、Sige5 から始めます。追加の同時サービス、フレーム バッファリング、または CPU/GPU 処理によってリソースが制限される場合は、Sige7 を検討してください。どちらを選択しても、特定の数の AI カメラ ストリームが保証されるわけではありません。

キューやメモリ転送を含め、フレームの到着から使用可能な結果が得られるまでの時間を測定します。 CPU のサイズ変更またはフレーム コピーが支配的である場合、推論時間の短縮とエンドツーエンドの遅延の低下が共存する可能性があります。 [RKNN-Toolkit2 リポジトリ](https://github.com/airockchip/rknn-toolkit2) には両方のプラットフォームがリストされていますが、各モデルを変換して、目的のターゲットかどうかを確認する必要があります。

### NAS、データロギング、ネットワークゲートウェイ {#nas-data-logging-and-network-gateways}

デュアル ギガビット イーサネットとシングル レーン NVMe 接続が要件を満たしている場合、Sige5 を評価する価値があります。 Sige7 は、デュアル 2.5GbE とより幅広い NVMe 接続を必要とする設計のための強力な出発点を提供します。これらはインターフェイスの違いであり、ファイル転送速度の測定値ではありません。

試用版には、暗号化、ファイルシステムの動作、小さなファイルへのアクセス、SSD の温度、停電からの回復が含まれます。チップ仕様の SATA コントローラーは、NVMe 専用ボード ソケットを SATA ソケットに変換しません。

### HMI、キオスク、ディスプレイ端末 {#hmi-kiosks-and-display-terminals}

定義された画面構成を持つターミナルでは、パネルのタイミング、タッチ入力、コンポジタ、ハードウェアのビデオパスを最初に証明します。実際のグラフィックや同時表示のワークロードがより多くのヘッドルームを必要とするときに RK3588 を評価します。SoC ディスプレイエンジンの総数から特定のマルチディスプレイの配置をサポートしていません。コネクタはリソースを共有し、BSP は組み合わせをサポートする必要があります。

### コンテナとエッジサービス {#containers-and-edge-services}

データベース、メッセージブローカー、およびインフェレンスサービスを実行しているゲートウェイの場合、OS、モデル、フレームバッファ、ファイルシステムキャッシュ、およびピークキューの予算メモリが一緒に実行されます。 32 GBを提供するRK3588製品は、測定メモリの要件が16 GBを超えた場合に役立ちます。 コンテナは、ハードウェアの依存性を取り除きません:GPU、NPUおよびメディアアクセスは、ホストカーネル、デバイス権限、および互換性のあるユーザースペースライブラリに依存しています。

## 5. .. ハードウェアを凍結する前にLinuxイメージを選択します {#5-choose-the-linux-image-before-freezing-the-hardware}

「Linux のブート」と「すべてのアクセラレータがアプリケーションで動作する」は異なる受け入れポイントです。 [ArmSoM の入門ドキュメント](https://docs.armsom.org/getting-started) で正確なボードに推奨されているイメージから開始し、そのカーネルとパッケージのバージョンを記録します。

| ソフトウェア層 | 設計に着手する前に確認する |
|---|---|
| ブートローダー、カーネル、デバイスツリー | 正しいボード リビジョン、レギュレーターのセットアップ、ピンの多重化、および有効なペリフェラル |
| グラフィックスとディスプレイ | カーネルドライバー、Mesa またはベンダーのユーザースペース、コンポジター、および必要な API バージョン |
| ビデオおよび画像処理 | MPP/RGA ライブラリとアプリケーションの実際のアクセラレーション統合 |
| NPU | 変換ターゲット、RKNN ランタイム、ドライバーの互換性、モデルの精度 |
| 製品のメンテナンス | イメージの更新、セキュリティ修正、回復手順、所有するリリースのベースライン |

[Rockchip MPP](https://github.com/rockchip-linux/mpp) はメディア処理コンポーネントを提供します。 FFmpeg または GStreamer をインストールするだけでは、選択したビルドでそれらが使用されていることが証明されません。代表的なファイルを再生しながら、アプリケーション ログと CPU 負荷を確認します。ベンダー BSP とアップストリーム指向のディストリビューションは、同じボード上でも異なる機能セットを公開できます。

RKNN-Toolkit2 変換の場合は、必要に応じて `target_platform="rk3576"` または `target_platform="rk3588"` を使用し、個別のモデル アーティファクトを保持します。変換されたモデル、NPU コア マスク、ブート イメージ、またはデバイス ツリーを 2 つのプラットフォーム間で変更せずにコピーできると想定しないでください。モデル、調整データ、SDK/ランタイムのバージョンを展開記録に保存します。

## 6. .. Linux のプロトタイプを実際のコマンドで調べる {#6-inspect-a-linux-prototype-with-real-commands}

次のコマンドはシステム情報を読み取ります。ストレージをフラッシュしたり、クロック設定を変更したりしません。これらは、Android ADB ではなく、Linux シェルの例です。利用可能かどうかはイメージによって異なります。ユーティリティが欠落していたり​​、アクセス許可が制限されていても、ハードウェアが存在しないという証拠にはなりません。

### ボード、OS、メモリを特定する {#identify-the-board-os-and-memory}

```bash
uname -a
cat /etc/os-release
for f in /proc/device-tree/model /proc/device-tree/compatible; do
  if [ -r "$f" ]; then
    printf '\n%s\n' "$f"
    tr '\000' '\n' < "$f"
  fi
done
command -v lscpu >/dev/null 2>&1 && lscpu
free -h
lsblk -o NAME,SIZE,TYPE,FSTYPE,MOUNTPOINT
```

`MemTotal`/`free` は、Linux で使用可能なメモリをレポートします。予約領域があるため、物理 RAM 容量を下回る可能性があります。 `lsblk` はアクティブなストレージ配置を識別します。これはスループット テストではありません。これらの出力だけでなく、ボードのラベルからハードウェア リビジョンを記録します。

### PCIe、USB、およびネットワークリンクを確認してください {#check-pcie-usb-and-network-links}

```bash
command -v lspci >/dev/null 2>&1 && lspci -nn
command -v lsusb >/dev/null 2>&1 && lsusb -t
for d in /sys/bus/pci/devices/*; do
  [ -d "$d" ] || continue
  printf '\n%s\n' "${d##*/}"
  for f in current_link_speed current_link_width; do
    [ -r "$d/$f" ] && { printf '%s: ' "$f"; cat "$d/$f"; }
  done
done
if command -v ethtool >/dev/null 2>&1; then
  for d in /sys/class/net/*; do
    name=${d##*/}
    [ "$name" = lo ] && continue
    printf '\n%s\n' "$name"
    ethtool "$name"
  done
fi
```

PCIe 値は現在のリンク状態であり、帯域幅のベンチマークではありません。アプリケーションのパフォーマンスを比較する前に、狭いリンク、予期しない世代、USB 2.0 フォールバック、または 100 Mb/s イーサネット ネゴシエーションを調査してください。イメージにこれらのユーティリティが含まれていない場合、一般的な Debian/Ubuntu パッケージ名は `pciutils`、`usbutils`、および `ethtool` です。

### カメラとディスプレイのエンドポイントを見つける {#find-camera-and-display-endpoints}

```bash
command -v v4l2-ctl >/dev/null 2>&1 && v4l2-ctl --list-devices
if command -v media-ctl >/dev/null 2>&1; then
  for d in /dev/media*; do
    [ -e "$d" ] || continue
    media-ctl -d "$d" -p
  done
fi
for d in /sys/class/drm/card*-*; do
  [ -r "$d/status" ] || continue
  printf '\n%s\n' "${d##*/}"
  cat "$d/status"
  [ -r "$d/modes" ] && cat "$d/modes"
done
```

`/dev/video*` の存在は、それがあなたのカメラであることを証明するものではありません。コーデック デバイスもビデオ ノードを使用する場合があります。センサーとメディア グラフを特定し、ボードでサポートされているサンプルでキャプチャします。 DRM によってリストされている HDMI モードは宣伝されたモードであり、レンダリングまたは再生パイプライン全体がそのモードを維持していることを証明するものではありません。 `v4l2-ctl` と `media-ctl` は通常、`v4l-utils` によって供給されます。

### ワークロード中の温度と頻度を観察する {#observe-temperature-and-frequency-during-your-workload}

```bash
for d in /sys/class/thermal/thermal_zone*; do
  [ -r "$d/temp" ] || continue
  printf '%s ' "${d##*/}"
  [ -r "$d/type" ] && tr '\n' ' ' < "$d/type"
  cat "$d/temp"
done
for d in /sys/devices/system/cpu/cpufreq/policy*; do
  [ -d "$d" ] || continue
  printf '\n%s\n' "${d##*/}"
  for f in scaling_governor scaling_cur_freq scaling_max_freq; do
    [ -r "$d/$f" ] && { printf '%s: ' "$f"; cat "$d/$f"; }
  done
done
```

サーマルゾーン温度は、通常、ミリ度摂氏温度です。 示されているcpufreq値は、kHzです。 ゾーン名と露出したファイルは、BSPに依存します。 これらの読書はスナップショットで、電気的電力や回転の証拠を測定しません。 同じワークロードの下での観察を繰り返し、温度とレイテンシの周波数変化を相関します。

## 7. . 決定を変更できる受入試験を実行 {#7-run-an-acceptance-test-that-can-change-the-decision}

![Edge Linux 検証パイプラインと各段階に必要な測定](/assets/002-rk3576-vs-rk3588-edge-linux-validation.svg)

両方の候補で同じ入力データ、モデル設定、サービス構成を使用します。ボード固有のドライバーとターゲット固有のモデル変換を許可し、それらの違いを記録します。 「2 台の 1080p カメラ ストリームとイベント録画」などの要件の例はテスト定義であり、どちらかの製品が既にその要件に合格しているという主張ではありません。

| 受付エリア | 記録 | 解決すべき一般的な問題 |
|---|---|---|
| 機能範囲 | 必要なすべてのペリフェラルおよび同時モード | コネクタは存在しますが、ドライバーまたは共有リソースが利用できません |
| アプリケーションのパフォーマンス | 持続的なスループット、p50/p95 レイテンシー、およびキューの深さ | CPU の前処理またはバッファ コピーが NPU 時間を支配します |
| メモリとストレージ | ピークメモリ、スワップアクティビティ、書き込み動作、および空き領域 | ワーキング セットまたはレコーディング バーストが予算を超えています |
| 継続稼働 | 作業負荷の継続時間、周囲条件、筐体および温度 | 熱または電力の制限により、ウォームアップ後のパフォーマンスが変化します |
| リカバリとアップデート | 再起動、ペリフェラルの再接続、およびロールバックの結果 | 更新後に成功したラボ実行を再現できなくなる |

テストの前にプロダクト条件からパス/失敗の限界を置いて下さい。冷却、貯蔵、電源およびキャリアの仕事を含む総システム費用を、比較して下さい;一般的な「RK3576は破片の名前から次のより少ない力を使用します」結論を。

## 8. . よくある質問 {#8-common-selection-questions}

### 同じ6 TOPSということはAIの性能も同じということなのでしょうか？ {#does-the-same-6-tops-mean-the-same-ai-performance}

いいえ。RK3576の記載された図には、スパリティー状態とモデル/オペレータのサポート、データの動き、スケジューリングも問題です。同じモデルの精度とエンドツーエンドのレイテンシを意図したソフトウェアスタックと比較します。

### Sige5 のイメージを Sige7 で再利用できますか? {#can-i-reuse-a-sige5-image-on-sige7}

各ボードに正しい画像を使用してください。アプリケーション ソースまたはポータブル コンテナは再利用可能ですが、ブート コンポーネント、デバイス ツリー、およびアクセラレータ ライブラリはプラットフォーム固有の検証が必要です。

### RK3588SはRK3588と交換できますか? {#is-rk3588s-interchangeable-with-rk3588-here}

いいえ。 RK3588S には、異なる周辺リソースがあります。 この比較の Sige7 PCIe とネットワークステートメントは、CM7S や Sige7S ではなく Sige7 を記述します。 これらの製品を選択する前に、別の [RK3588S ガイド](/ja/articles/rk3588s-chip-guide/)を参照してください。

### どの ArmSoM 製品から始めるべきですか? {#which-armsom-product-should-i-start-with}

[Sige5](https://www.armsom.org/sige5)または[Sige7](https://www.armsom.org/sige7)を使用して、アクセス可能な周辺機器やソフトウェアを検証します。 CM5、AIM7、またはLM7に移動すると、キャリア、サイズ、製造要件が明確になります。 実際のボードマニュアルは、その移行全体に要件テーブルの横にあることを確認してください。

## 9. 実装ガイドに進みます。 {#9-continue-with-the-implementation-guides}

- [RK3576チップアーキテクチャと応用計画](/ja/articles/rk3576-chip-guide/)
- [RK3588チップアーキテクチャと応用計画](/ja/articles/rk3588-chip-guide/)
- [RKNN2対RKNN3:正しいNPUソフトウェアスタックを選択](/ja/articles/rockchip-npu-rknn2-rknn3-getting-started/)
- [Rockchip MPP 開発ガイド](/ja/articles/089-rockchip-mpp/)
- [Sige5 および Sige7 による Armbian プロジェクト](/ja/articles/sige5-sige7-armbian-projects/)
