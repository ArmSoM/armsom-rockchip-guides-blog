---
title: RK3528/RK3528A熱設計および生産:冷却、退潮および湿気制御
description: RK3528/RK3528A熱設計および生産:冷却、退潮および湿気制御。 エンジニアリングタスク、ブート、パワー、DDRからインターフェイス、PCB、熱設計、生産まで、V1.0ガイドの両方をお読みください。
excerpt: RK3528/RK3528A熱設計および生産:冷却、退潮および湿気制御。 エンジニアリングタスク、ブート、パワー、DDRからインターフェイス、PCB、熱設計、生産まで、V1.0ガイドの両方をお読みください。
translation_key: rk3528-rk3528a-thermal-assembly-storage
slug: rk3528-rk3528a-thermal-assembly-storage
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
image: /assets/rk3528-hardware-series/rk3528-p161.webp
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

# RK3528/RK3528A熱設計および生産:冷却、退潮および湿気制御

このエンジニアリングトピックは、中国RK3528 V1.0(2023-05-25)とRK3528A V1.0(2023-07-12)のハードウェアガイドに基づいています。 PDFの逐次翻訳ではありません。 議論された章は、ドロップインチップの互換性を確立しない密接に整列されます。 オフィシャル[Sige1ボードのドキュメンテーション](https://docs.armsom.org/armsom-sige1)は、ArmSoM [Sige1](https://www.armsom.org/sige1)でRK3528を識別し、関連するアプリケーションを評価する製品を提供します。 これは、RK3528AボードとしてSige1を識別したり、チップの交換性を確立しません。 SoC 参照回路は Sige1 の回路図ではありません。 実際の製品にピン、パッケージ、BSP/SDK、カーネル、ボードリビジョンを確認します。 値は、ArmSoMハードウェア測定ではなく、ソース参照です。

**§4、§6–7; PDF 152–164**

## サーマルシミュレーションはArmSoM測定ではありません {#thermal-simulation-is-not-an-armsom-measurement}

ソースは、熱シンクなしで140×180mm、1.6mm、4層JEDEC PCBでFEMを使用します。 実質のエンクロージャ、銅区域、気流およびワークロードは異なります;シミュレーションの抵抗は実質の接合部温度か支えられた性能を確立できません。 Linux セクションでは、デフォルトで Power_allocator と、Power アロケータ、ステップ ワイズ、フェアシェア、ユーザースペースをリストします。 実際のBSPでしきい値、回転および回復を確認し、持続的な頻度、周囲温度およびホットスポットを1つの温度スクリーンショットではなく記録します。

## レイアウトとアセンブリは、両方の信頼性に影響を与えます {#layout-and-assembly-both-affect-reliability}

ガイドは、集中熱を避けるために、SOCとDC/DCの間の約20-50mmを示唆しています。 負荷のためのサイズの高電流銅; できれば1.5球ごとの1つの最低の参照が付いている各地上の球を、与えます。 退潮プロファイルは、ベンダープロセスの参照と実際の熱量、オーブン、ペーストの調整が必要です。 ソースは、ペーストストレージを2〜10°Cで指定し、3〜4hの加熱、その後3〜5minまたは機械混合のための手動混合を3分測定します。 これらは、すべてのペーストブランドのための普遍的なリリース基準ではありません。製造記録は、実際の材料と認定プロセスを識別しなければなりません。

## 累積暴露時間でMSL3を管理 {#manage-msl3-with-cumulative-exposure-time}

どちらのガイドもMSL3としてチップを分類します。 袋の入り口からの退潮への累積時間は、≤30°C/60%RHの168hです; ソースはまた10%RHの下で乾燥した貯蔵を 指定します。 真空パックされた貯蔵の参照は12か月の≤40°Cおよび<90%RHです。 露出超過や異常な湿度カードの場合は、リベークテーブルとパッケージラベルを使用してください。 MSL1行には、異常な「≤300°C」が含まれています。レビューノートに保持され、ストレージガイダンスとして使用されていません。 下表は、任意の組み立てボードやバッテリーではなく、厚さ≤1.4mm、MSL3の最小焼く時間を与えます。

## 参照パラメータ {#reference-parameters}

| アイテム | ソース値 |
| --- | --- |
| 焼く 125°C +10/-0°C: 超過しました >72h/≤72h | 9h / 7h |
| 焼く 90°C +8/-0°C: 超過しました >72h/≤72h | 33h / 23h |
| 焼く 40°C +5/-0°C: 超過しました >72h/≤72h | 13日間/ 9日 |


## ソースイラストと場所 {#source-illustrations-and-locations}

対応する英語の原本は供給されません。 中国語PDFは、以下の4つの言語で、チップと物理的なページごとにラベルを付けて使用しています。 RK3528の画像はRK3528Aイメージとして提示されていません。

[![RK3528・RK3528/RK3528A熱設計・製作:冷却、リフロー、湿気制御・PDF 161](/assets/rk3528-hardware-series/rk3528-p161.webp)](/assets/rk3528-hardware-series/rk3528-p161.webp)

RK3528・CN・PDF 161

[![RK3528・RK3528/RK3528A熱設計・製作:冷却、リフロー、湿気制御・PDF 163](/assets/rk3528-hardware-series/rk3528-p163.webp)](/assets/rk3528-hardware-series/rk3528-p163.webp)

RK3528・CN・PDF 163

[![RK3528・RK3528/RK3528A熱設計・製作:冷却、リフロー、湿気制御・PDF 160](/assets/localized/figures/en/8363324d425f4f899a21.webp)](/assets/localized/figures/en/8363324d425f4f899a21.webp)

RK3528・CN・PDF 160

[![RK3528A・RK3528/RK3528A熱設計・製作:冷却、リフロー、湿気制御・PDF 161](/assets/rk3528-hardware-series/rk3528a-p161.webp)](/assets/rk3528-hardware-series/rk3528a-p161.webp)

RK3528A・CN・PDF 161

[![RK3528A・RK3528/RK3528A熱設計・製作:冷却、リフロー、湿気制御・PDF 163](/assets/rk3528-hardware-series/rk3528a-p163.webp)](/assets/rk3528-hardware-series/rk3528a-p163.webp)

RK3528A・CN・PDF 163

[![RK3528A・RK3528/RK3528A熱設計・製作:冷却、リフロー、湿気制御・PDF 160](/assets/localized/figures/en/9b5071209ce85dd1ebb6.webp)](/assets/localized/figures/en/9b5071209ce85dd1ebb6.webp)

RK3528A・CN・PDF 160

## 開発・文書化 {#development-and-documentation}

独自のドキュメントからArmSoM製品を選択します。このシリーズは、ArmSoMがRK3528 / RK3528Aボードを提供すると主張していません。 既存のArmSoMボードのインターフェースとソフトウェア経験により、ワークフローを通知できますが、これらの電圧、ピン、PCBルールは変更できません。

- [ArmSoM](https://www.armsom.org/)・[ArmSoM Docs](https://docs.armsom.org/)
- [RK3528/RK3528A ハードウェア設計:9つの工学トピック](/ja/articles/rk3528-rk3528a-hardware-design-series/)
- [RK3528/RK3528A PCBレビュー: スタックアップ、ファンアウト、パスと保護](/ja/articles/rk3528-rk3528a-pcb-stackup-signal-integrity/)
