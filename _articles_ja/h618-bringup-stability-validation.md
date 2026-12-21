---
title: 'H618 持ち上がりおよび安定性: 書き込み、DDR および欠陥の分離'
description: 'H618 の持ち上がりおよび安定性: 書き込み、DDR および欠陥分離 — ソースベースの回路の制約、変数および検証。'
excerpt: 'H618 持ち上がりおよび安定性: 書き込み、DDR および欠陥の分離'
translation_key: h618-bringup-stability-validation
slug: h618-bringup-stability-validation
lang: ja
date: '2026-11-10'
author: ArmSoM 編集部
category: production
products: []
tags:
- H618
- ハードウェア設計
- オールウィンター
image: /assets/localized/figures/en/61f64d99e36d50511c40.webp
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

# H618 持ち上がりおよび安定性: 書き込み、DDR および欠陥の分離

プラットフォーム参照用のソースコードベースのハードウェア設計トピックです。対応するArmSoMボードは確認できません。 パラメータは、ArmSoM測定ではなく、ソース参照です。 シリコンリビジョン、PCB、SDK/BSP、カーネル、ファームウェア、周辺仕様を実装前にチェックします。

**デバッグV1.1 PDF 4–17; 安定性チェックリストF01 PDF 5–12**

## 失敗ステージを探します {#locate-the-failing-stage}

電源を外すと、DCIN、CPU、GPU、SYS、DRAM、PLLをチェックして、短時間ではんだジョイントを検査します。 ソースは、5V を初期検査用500mA 制限で使用し、フルロード電力定格ではありません。 レールが不在の場合、レギュレータと絶縁体とパワーの負荷障害を分離し、誘導器の両側の測定を行います。 リセットリリース、24MHzの振動とUSB0の列挙をチェックします。 正しい電圧はチェックポイントを通過します。システム全体が動作する証明はありません。

## 書き込みし、シリアル診断 {#flashing-and-serial-diagnostics}

ソースはフェニックス・スーツ、PhoenixUSB Pro とまったく同じ使用しません。 ファームウェアなしでUSB0を使用してください。ファームウェア、電源オフ、USBを接続しながらUBOOTを保持します。 また、FEL の接地にフラッシュ CLK を引っ張るサービス手順について説明します。そのような操作の前に正しいボードテストポイントと電源状態を識別します。 ログ内のBOOT_Selectと`need secure img`をチェックするための自動書き込み呼び出しを繰り返しました。 SDCARD0のシリアル・マウジングによって、D3は板TXおよびCLK板RXです。 実際のIOレベルにマッチする。アダプターVCCは普遍的な電源ではありません。

## DDRと動的負荷 {#ddr-and-dynamic-load}

DDRTest1_2.apk の例は 1G の 512M RAM および 512 のほとんどの 256 で 1G のための選ぶ。 小さな割り当てで画面を移動し、256/512で20〜30個の詳細なサイクルを実行します。 ソースパス `/MNT/SDCARD/MEMTESTER.LOG.TXT` を保存し、`FAILURE` を検索します。 ターゲットのケース感度を確認してください。 ソースは設計中室温で12hのための3つの板を要求し、頻度評価のための少なくとも10の生産板。 これらは、ArmSoMの結果ではなく、要件です。 再開障害のCRCを追加。低周波での回復は、余白の問題を提案します, デバイス資格ではありません.

## 測定および未解決のソースの問題 {#measurements-and-unresolved-source-issues}

負荷ピン付近のコンデンサーで測定し、プローブのグラウンドループを短くします。リップルとドロップ用の落下トリガーにACカップリングを使用します。 チェックリストは、mV見出しの下1200000/1320000の`1.05/1.1`を印刷します。 次のページは、明示的に1.05V / 1.1Vを言います。 変形したテーブルをプログラミング値として使用しないでください。 無線LANの指示「20dB/-10dBより大きい反射」はまた確認を必要とします。 HDMI、USB、オーディオ、SD、イーサネット、検査供給、有効、継続性、波形およびはんだ付けのために、サンプルのカウントとリブート、再開および温度テストの期間を記録します。


## Source コマンド例 {#source-command-example}

ソースSDKのみに対応するcpufreq/debugfsノードで動作します。 試験の前に、知事と周波数を録音し、その後それらを復元します。 この記事ではこれらのコマンドは実行されません。

```sh
echo userspace > /sys/devices/system/cpu/cpu0/cpufreq/scaling_governor
echo 1008000> /sys/devices/system/cpu/cpu0/cpufreq/scaling_setspeed
cat /sys/devices/system/cpu/cpu0/cpufreq/cpuinfo_cur_freq
cat /sys/kernel/debug/cpufreq_table
```

## 参照図 {#reference-figures}

これらは、元の中国図ラベルを保持するページキャプチャです。 マッチング英語のエディションが見つかりませんでした。中国語のオリジナルを4言語で使用しています。 テキストパラメータと手順はコピー可能であり、サポートチェックをキャプチャします。 ページの数字は、物理的なPDFページです。

[![H618 持ち上がり、安定性: 書き込み、DDRおよび欠陥の分離・H618-18・PDF 8](/assets/localized/figures/en/61f64d99e36d50511c40.webp)](/assets/localized/figures/en/61f64d99e36d50511c40.webp)

[![H618 持ち上がり、安定性: 書き込み、DDRおよび欠陥の分離・H618-12・PDF 10](/assets/localized/figures/en/7c47a206885029fb7a4d.webp)](/assets/localized/figures/en/7c47a206885029fb7a4d.webp)

## ArmSoMプラットフォームの選択 {#choosing-an-armsom-platform}

ArmSoM プロジェクトでは、公式製品やドキュメントからプラットフォームを選択し、プロセッサ、インターフェイス、ソフトウェアのサポートを新たに確認します。 A733/H618回路は、別のSoCに仮定して転送されません。

- [ArmSoM](https://www.armsom.org/)
- [ArmSoM Docs](https://docs.armsom.org/)

## シリーズ読書 {#series-reading}

- [H618 最小システム: AXP313A、24MHz クロックとブート選択](/ja/articles/h618-power-clock-boot-design/)
- [H618 DDR と eMMC: テンプレート、インピーダンス、PCB レビュー](/ja/articles/h618-dram-emmc-pcb-design/)
- [H618 インターフェイス: USB、HDMI、イーサネットおよびESD レイアウト](/ja/articles/h618-interfaces-esd-layout/)
- [H618・シリーズ指数](/ja/articles/h618-hardware-design-series/)

<!-- editable-source-tables -->

## 付録: ソース動的テスト周波数/電圧テーブル {#appendix-source-dynamic-test-frequencyvoltage-table}

安定性チェックリスト F01・PDF 9

ソーステストファームウェアの期待値だけでなく、ユニバーサルH618 OPPs. ファームウェアテーブルを比較し、手動で電圧をコピーしないでください。 前ページ単位の対立は上記に記録されます。

| 周波数 kHz | 電圧 V |
| --- | --- |
| 480000 | 0.9 |
| 720000 | 0.9 |
| 936000 | 0.9 |
| 1008000 | 0.95 |
| 1104000 | 1.0 |
| 1200000 | 1.05 |
| 1320000 | 1.1 |
| 1416000 | 1.15 |
