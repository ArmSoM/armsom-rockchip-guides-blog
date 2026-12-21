---
title: 'RK3528/RK3528A PCBのレビュー: 積み重ね、fanout、リターン・パスおよび保護'
description: 'RK3528/RK3528A PCBのレビュー: スタックアップ、ファンアウト、パスと保護を返します。 エンジニアリングタスク、ブート、パワー、DDRからインターフェイス、PCB、熱設計、生産まで、V1.0ガイドの両方をお読みください。'
excerpt: 'RK3528/RK3528A PCBのレビュー: スタックアップ、ファンアウト、パスと保護を返します。 エンジニアリングタスク、ブート、パワー、DDRからインターフェイス、PCB、熱設計、生産まで、V1.0ガイドの両方をお読みください。'
translation_key: rk3528-rk3528a-pcb-stackup-signal-integrity
slug: rk3528-rk3528a-pcb-stackup-signal-integrity
lang: ja
date: '2026-11-10'
author: ArmSoM 編集部
category: production
products:
- Sige1
tags:
- RK3528
- RK3528A
- ハードウェア設計
image: /assets/localized/figures/en/568370375255c495ad75.webp
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

# RK3528/RK3528A PCBのレビュー: 積み重ね、fanout、リターン・パスおよび保護

このエンジニアリングトピックは、中国RK3528 V1.0(2023-05-25)とRK3528A V1.0(2023-07-12)のハードウェアガイドに基づいています。 PDFの逐次翻訳ではありません。 議論された章は、ドロップインチップの互換性を確立しない密接に整列されます。 オフィシャル[Sige1ボードのドキュメンテーション](https://docs.armsom.org/armsom-sige1)は、ArmSoM [Sige1](https://www.armsom.org/sige1)でRK3528を識別し、関連するアプリケーションを評価する製品を提供します。 これは、RK3528AボードとしてSige1を識別したり、チップの交換性を確立しません。 SoC 参照回路は Sige1 の回路図ではありません。 実際の製品にピン、パッケージ、BSP/SDK、カーネル、ボードリビジョンを確認します。 値は、ArmSoMハードウェア測定ではなく、ソース参照です。

**§3.1–3.3.2;§5;PDF 88–126、156–158**

## 製作者との最初のスタックアップを合意 {#agree-the-stackup-with-the-fabricator-first}

ソーステキストは、トップ-GND-POWER-BOTTOM、1.6mmの厚さと1oz銅を基準として明示的に使用しています。 図3-1と3-2キャプションは、6つのレイヤーを決して言う。 このソースの矛盾を保存します。キャプションは6層の設計を確立しません。 素材やレイヤーのカウント変更が生じた場合は、ファクトリエーターはシングルエンドおよび差分インピーダンスを再計算します。 地上隣接するSOC、可能な隣接する信号、地面の横の電力を置き、構造的および銅の対称性を維持します。

## 戻りパスを保存しなければならない {#fanout-must-preserve-the-return-path}

外側の3つのBGAリング例では、外側のボールパターンで4milエスケープトとギャップを使用します。 パッケージ、パッド、プロセス固有のテンプレートで、ユニバーサルボードのトレース幅ではありません。 分割、レイヤー変更、バイス変更、高速リターン電流の変更 電源、DCドロップ、電流容量、およびローカル幅の前のデカップリング ループを見直して下さい。 差分ペアの場合、長さと間隔を調整する前に、連続参照グラウンドを確保します。 コネクタ、フィルタ、ESDパッドはインピーダンスチャンネルの一部です。

## ESDとEMIは、最終追加コンポーネントではありません {#esd-and-emi-are-not-a-final-added-component}

コネクターに密接に保護を置いて、排出はSoCの前にTVSを満たします。 グラウンドループを短くし、十分なビアスを提供します。 ボードエッジから少なくとも5mmをリセット、クロック、割込みネットを保持します。 時計シリーズ抵抗器は、ソースに座っています。ガイドはSoCから抵抗器まで<400milに制限します。 パワープレーンプルバックは、Hがパワーツーグラウンド分離である20Hとして提案されます。 一般的なESDテキストは2.2〜10Ω基板対板抵抗を与え、インターフェースチャプターは22〜100Ωを付与します。1つのグローバル値を適用しません。 波形、サージ、エラーテストで選択します。 シールドとヒートシンクは、システムレベルのエミッションチェックも必要です。

## 参照パラメータ {#reference-parameters}

| アイテム | ソース値 |
| --- | --- |
| 参照の積み重ねテキスト | 4層 PTH; 1.6mm; 1oz |
| 外リングのファンアウト例 | 4milの |
| 敏感な網の端の間隔 | ≥5mm |
| クロックソースから抵抗器までの距離 | <400mil> |


## ソースイラストと場所 {#source-illustrations-and-locations}

対応する英語の原本は供給されません。 中国語PDFは、以下の4つの言語で、チップと物理的なページごとにラベルを付けて使用しています。 RK3528の画像はRK3528Aイメージとして提示されていません。

[![RK3528 · RK3528 / RK3528A PCBレビュー: スタックアップ、ファンアウト、パスと保護を返し· PDF 88](/assets/localized/figures/en/568370375255c495ad75.webp)](/assets/localized/figures/en/568370375255c495ad75.webp)

RK3528・CN・PDF 88

[![RK3528 · RK3528 / RK3528A PCBレビュー: スタックアップ、ファンアウト、パスと保護を返し· PDF 89](/assets/localized/figures/en/20a6fa5aa0c34d20fe39.webp)](/assets/localized/figures/en/20a6fa5aa0c34d20fe39.webp)

RK3528・CN・PDF 89

[![RK3528A · RK3528 / RK3528A PCBレビュー: スタックアップ、ファンアウト、パスと保護を返し· PDF 88](/assets/localized/figures/en/8aa5397895ff874853b8.webp)](/assets/localized/figures/en/8aa5397895ff874853b8.webp)

RK3528A・CN・PDF 88

[![RK3528A · RK3528 / RK3528A PCBレビュー: スタックアップ、ファンアウト、パスと保護を返し· PDF 89](/assets/localized/figures/en/ec98317b8dbba4f16126.webp)](/assets/localized/figures/en/ec98317b8dbba4f16126.webp)

RK3528A・CN・PDF 89

## 開発・文書化 {#development-and-documentation}

独自のドキュメントからArmSoM製品を選択します。このシリーズは、ArmSoMがRK3528 / RK3528Aボードを提供すると主張していません。 既存のArmSoMボードのインターフェースとソフトウェア経験により、ワークフローを通知できますが、これらの電圧、ピン、PCBルールは変更できません。

- [ArmSoM](https://www.armsom.org/)・[ArmSoM Docs](https://docs.armsom.org/)
- [RK3528/RK3528A ハードウェア設計:9つの工学トピック](/ja/articles/rk3528-rk3528a-hardware-design-series/)
- [RK3528/RK3528A ネットワーキングと制御: RGMII、PHY、UART、I2C、PWM](/ja/articles/rk3528-rk3528a-ethernet-control-interfaces/)
- [RK3528/RK3528A熱設計と生産:冷却、リフロー、湿気制御](/ja/articles/rk3528-rk3528a-thermal-assembly-storage/)
