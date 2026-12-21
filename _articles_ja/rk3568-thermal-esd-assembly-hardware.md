---
title: RK3568の生産の検討:熱設計、ESD、アセンブリおよび貯蔵
description: RK3568の生産検討:熱設計、ESD、アセンブリおよび貯蔵 — ソースベースの回路、インターフェイスの制約、PCBおよび検証境界。
translation_key: rk3568-thermal-esd-assembly-hardware
slug: rk3568-thermal-esd-assembly-hardware
lang: ja
date: '2026-11-10'
author: ArmSoM 編集部
category: production
products:
- Sige3
tags:
- RK3568
- ハードウェア設計
- PCB
image: /assets/localized/figures/en/cf26b76c5584278ee111.webp
excerpt: RK3568の生産検討:熱設計、ESD、アセンブリおよび貯蔵 — ソースベースの回路、インターフェイスの制約、PCBおよび検証境界。
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

# RK3568の生産の検討:熱設計、ESD、アセンブリおよび貯蔵

本シリーズでは、RK3568 Hardware Design Guide V1.1（中国語、2021-06-08）と、別冊の High Speed PCB Design Guide V1.0.0（英語、2021-04-12）を、設計時の疑問に沿って整理します。ArmSoM [Sige3](https://www.armsom.org/sige3) は RK3568B2 を搭載しています。[ボードの資料](https://docs.armsom.org/armsom-sige3)は、各設計テーマを学び評価する際の製品側の参考になります。SoC のリファレンス回路は、Sige3 の全回路や利用可能な全インターフェースを示すものではありません。SDK/BSP、カーネル、シリコンのリビジョン、ファームウェア、周辺機器の組み合わせを確認してください。数値は原資料に基づく参考値であり、ArmSoM によるハードウェア実測値ではありません。

**CN V1.1 §4–7 · PDF 190–199**

## 温度結果は特定の条件に属します {#thermal-results-belong-to-specific-conditions}

ソースシミュレーションは、FCBGA636、19×19mm、0.65mmピッチ114.3×101.6mm、1.6mm-thick、4層EVB PCBをヒートシンクなし使用しています。 任意のキャリアやエンクロージャの接合温度保証ではありません。 表4-1の視覚検証はθJA=15.925°C/W、θJB=10.813°C/WおよびθJC=0.487°C/Wを与えます。 これらは、このプロジェクトから測定するものではありません。

## SoCを超えて熱設計を拡張 {#thermal-design-extends-beyond-the-soc}

ガイドは、SoCとRK809-5の20-50mmを推薦し、十分な銅と地面を経由して、濃縮熱源を避けます。 高電流銅は、その負荷を運ぶ必要があります。 クローズド製品を実際のCPU / GPU / NPU、ビデオおよびIOの対立性でテストし、周囲条件、ファームウェア、周波数、回転速度を記録します。 PMIC、誘導器、バックライト供給、SOCセンサーを測定します。

## ESDは、戻りパスに依存します {#esd-depends-on-return-paths}

外部コネクタや放電エントリポイントの近くに保護を配置し、表面地のリターンパスを保存します。 コネクターの地上部を通した信号の切口を避けて下さい。 ソースは、ボードエッジから少なくとも5mmで機密リセット、クロック、割込みネットを必要とします。 短いグラウンドパスでピンの近くにnPOR 100nFを保持してください。 エンクロージャ、盾、コネクターおよび供給の接地は排出の流れを一緒に定める。 ガイドはシステムEMC/ESDのテストを取り替えません。

## 再フローの前にMSL3を管理 {#manage-msl3-before-reflow}

ソースは、RK3568 を MSL3 として分類します。, 168 時間蓄積された露出の参照で ≤30°C/60%RH. 真空パックされた貯蔵はパッケージの分類の主題の≤40°C、<90%RH、最長12か月と述べられます。 パッケージの厚さを区別して下さい ≤1.4mm および床生命は 72h の上のか下で上回ります; 125°C、90°C および 40°C のための時間を混合しません。 ソースMSL1行には「≤300°C」が含まれています。この明らかなエラーが記録され、ストレージの指示ではありません。

## ソースパラメータと制約 {#source-parameters-and-constraints}

| アイテム | ソース参照 |
| --- | --- |
| MSL3の床の生命 | ≤30°C/60%RHの168h |
| パッケージの厚さ | ≤1.4mm |
| 再焼く 125°C +10/-0°C | >72h: 9h; ≤72h: 7h |
| 再焼く 90°C +8/-0°C | >72h: 33h; ≤72h: 23h |
| 再焼く 40°C +5/-0°C | >72h: 13d; ≤72h: 9d |

## ソース図 {#source-figures}

ソースページスクリーンショットは、回路ラベルとコンテキストを保存します。 記事のテキストとパラメータテーブルは編集可能になります。 中国語ガイドの英語版は付属していませんので、その数字は中国語を4つの言語で残しています。 別々の英語PCBガイドからのイメージはそれに応じて分類されます。 ページの参照は、物理的なPDFページです。

[![RK3568の生産の検討:熱設計、ESD、アセンブリおよび貯蔵–中国のハードウェア ガイド、PDF 190](/assets/localized/figures/en/cf26b76c5584278ee111.webp)](/assets/localized/figures/en/cf26b76c5584278ee111.webp)

中国語のハードウェア ガイド・PDF 190

[![RK3568の生産の検討:熱設計、ESD、アセンブリおよび貯蔵–中国のハードウェア ガイド、PDF 195](/assets/localized/figures/en/47267b7be6084de8cb64.webp)](/assets/localized/figures/en/47267b7be6084de8cb64.webp)

中国語のハードウェアガイド・PDF 195

[![RK3568の生産検討:熱設計、ESD、アセンブリおよび貯蔵–中国のハードウェア ガイド、PDF 198](/assets/localized/figures/en/ee0c81b8ca11f6ca0b89.webp)](/assets/localized/figures/en/ee0c81b8ca11f6ca0b89.webp)

中国語のハードウェアガイド・PDF 198

## さらなる読書と開発リソース {#further-reading-and-development-resources}

- [RK3568のハードウェア設計:10回路、PCBおよび生産のトピック](/ja/articles/rk3568-hardware-design-series/)
- [RK3568 PCBの設計: スタッキング、エスケープルーティングとリターンパス](/ja/articles/rk3568-pcb-stackup-return-path-design/)
- [ArmSoM Docs](https://docs.armsom.org/)
- [ArmSoM](https://www.armsom.org/)
