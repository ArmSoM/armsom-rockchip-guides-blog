---
title: Rockchipパワー損失保護:eMMC / UFS、PMICの閾値とリセットガイドを完了
description: Rockchipパワー損失保護:完全なeMMC / UFS、PMICの閾値とリセットガイド — RK806、RK817 / RK809、RK801、RK805、V1.0.0。
translation_key: 098-rockchip-power-loss-protection
slug: 098-rockchip-power-loss-protection
lang: ja
date: '2026-10-23'
author: ArmSoM 編集部 · Rockchip 資料に基づく
category: power
products: []
tags:
- ArmSoM
- Rockchip
- eMMC
- UFS
- PMIC
- RK3588
excerpt: Rockchipパワー損失保護:完全なeMMC / UFS、PMICの閾値とリセットガイド — RK806、RK817 / RK809、RK801、RK805、V1.0.0。
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

# Rockchipパワー損失保護:eMMC / UFS、PMICの閾値とリセットガイドを完了

この記事では、中国RK-KF-YF-C45 / V1.0.0ソースの完全な技術的な体を保存します。 対応する英語PDFが供給されていません。 英語、ロシア語、ドイツ語は完全に中国元の翻訳をしています。 ソースには独立した技術的なイメージはありません。 パッチは編集可能なコードではなく、英語の数字を浄化します。 ソースリストは特定のカーネルバージョンなしで「すべての製品」が、これはすべてのArmSoMボードにアプリケーパビリティを確立しません。 これはプラットフォーム参照のみです。実際のボードの SoC、PMIC モデルと配線、eMMC/UFS サポートリスト、供給電圧のデケイ、リセットタイミング、SDK/BSP、U ボットおよびカーネルブランチを確認します。元の RK3588 DTS パスは、ArmSoM のテストまたはユニバーサルパッチではなく、ベンダーの例です。ハードウェアの電源損失、データ信頼性、および閾値測定は行いません。

> しきい値を変更する前に、ハードウェアを評価します。誤った不足電圧リセット設定は、リセットループやデータ破損を引き起こす可能性があります。パッチ、ファームウェアの点滅または電源損失のテストはここで実行されません。ソースワーディング「3.2Vデフォルト閾値」は、2700mVの古いパッチ値とは異なります。どちらも保存され、文書化され、サイレントに再調整されていません。

[ArmSoM Docs](https://docs.armsom.org/)・[Rockchipカーネル](https://github.com/rockchip-linux/kernel)・[EDITORIAL-NOTES](/docs/rockchip-power-loss-protection/EDITORIAL-NOTES.md)

## 1. . 導入事例 {#1-introduction}

組込みシステム、産業機器、家電製品の設計者向けに、予期しない電力損失時におけるeMMC/UFSストレージのデータを保護するための実装スキームを提供します。

パワーロスリセット電圧を要求するサポートリストにマークされているモデルについては、以下の適切な電源供給スキームを適用します。

未熟なモデルでは、予期しない問題が発生することも、これらの実装スキームを参照するかもしれません。

## 2. . パワーロス保護スキーム {#2-power-loss-protection-schemes}

選択したeMMCおよびUFSデバイスは、Rockchipが公開したサポートリストのモデルで、予期しない電力損失の信頼性試験を通過していることを確認する必要があります。

予期しない損失が発生した場合、eMMC(またはUFS)VCCが通常の範囲内で残っている間、コントローラをリセットすると、システム電力消費量を減らし、VCCデキャッセイ時間を延長します。 コントローラは、誤ったデータ書き込みやアドレスの不整列を回避し、eMMC(またはUFS)にデータを送信を停止します。

### 2.1 RK806 {#21-rk806}

カーネル DTS を変更して、シャットダウン電圧 (`shutdown_voltage_threshold`) を 3.2V に上げます。 PMIC 入力が 3.2V 以下に落ちるとき (ソースの “デフォルト閾値” と呼ばれます)、 PMIC は、自動的にコントローラーをリセットします。

以下は参照パッチです。異なるプロジェクトでは、異なるファイルに変更が必要となる場合があります。

```diff
diff --git a/arch/arm64/boot/dts/rockchip/rk3588-rk806-single.dtsi b/arch/arm64/boot/dts/rockchip/rk3588-rk806-single.dtsi
index 62f3403789b7..df6c601a468b 100644
--- a/arch/arm64/boot/dts/rockchip/rk3588-rk806-single.dtsi
+++ b/arch/arm64/boot/dts/rockchip/rk3588-rk806-single.dtsi
@@ -30,7 +30,7 @@ rk806single: rk806single@0 {
                /* 2800mv-3500mv */
                low_voltage_threshold = <3000>;
                /* 2700mv-3400mv */
-               shutdown_voltage_threshold = <2700>;
+               shutdown_voltage_threshold = <3200>;
                /* 140 160 */
                shutdown_temperture_threshold = <160>;
                hotdie_temperture_threshold = <115>;
```

### 2.2 RK817/RK809 {#22-rk817rk809}

U-Boot に次のパッチを適用します。 PMIC の入力電圧が 3.2V の下落したときに (ソースは、この「デフォルト閾値」を呼び出します)、PMIC は、自動的にコントローラーをリセットします。

```diff
From 571669bdf3facc1d25f746630dd42236ffb55811 Mon Sep 17 00:00:00 2001
From: Shengfei Xu <xsf@rock-chips.com>
Date: Tue, 27 May 2025 17:52:50 +0800
Subject: [PATCH] pmic: rk8xx: rk809/rk17: Configure low-voltage shutdown
 threshold
Set low-voltage shutdown threshold to 3200mV
Change-Id: Icdf6b8cfdae9a91d6c7d71ee0e1130968804a3e6
Signed-off-by: Shengfei Xu <xsf@rock-chips.com>
---
 drivers/power/pmic/rk8xx.c | 2 +-
 include/power/rk8xx_pmic.h | 2 +-
 2 files changed, 2 insertions(+), 2 deletions(-)
diff --git a/drivers/power/pmic/rk8xx.c b/drivers/power/pmic/rk8xx.c
index 0820881a80c..da92ea4e36e 100644
--- a/drivers/power/pmic/rk8xx.c
+++ b/drivers/power/pmic/rk8xx.c
@@ -172,7 +172,7 @@ static struct reg_data rk817_init_reg[] = {
  * the under-voltage protection will shutdown the LDO3 and reset the PMIC
  */
    { RK817_BUCK4_CMIN, 0x6e, 0x6e},
-   { RK817_PMIC_SYS_CFG1, 0x20, 0x70},
+   { RK817_PMIC_SYS_CFG0, 0x24, 0x7f},
    /* Set pmic_sleep as none function */
    { RK817_PMIC_SYS_CFG3, 0x00, 0x18 },
    /* GATE pin function: gate function */
diff --git a/include/power/rk8xx_pmic.h b/include/power/rk8xx_pmic.h
index 068f009942c..edf90d33513 100644
--- a/include/power/rk8xx_pmic.h
+++ b/include/power/rk8xx_pmic.h
@@ -213,7 +213,7 @@ enum {
 #define RK8XX_ID_MSK   0xfff0
 #define RK817_PMIC_CHRG_TERM   0xe6
-#define RK817_PMIC_SYS_CFG1    0xf1
+#define RK817_PMIC_SYS_CFG0    0xf1
 #define RK817_PMIC_SYS_CFG3    0xf4
 #define RK817_GPIO_INT_CFG 0xfe
---
2.34.1
```

### 2.3 RK801 {#23-rk801}

供給がデフォルトで3.6Vの下落したときにコントローラーを再設定する;パッチ更新は必要ありません。

### 2.4 RK805 {#24-rk805}

RK805は、低電圧でコントローラーをリセットするサポートをサポートしていません。より高いリセット電圧を必要とするサポートリストにマークされているeMMC(UFS)デバイスを使用することは推奨されません。

### 2.5 外部リセットIC {#25-external-reset-ic}

リセットICは、eMMC VCC供給を監視します。 しきい値電圧≥2.93VでリセットICを選択します。 VCCが2.93Vの下落すると、リセットICはすぐにコントローラーをリセットします。

### 2.6 バックアップ電源 {#26-backup-power-supply}

バックアップ電池またはコンデンサー供給のシステムでは、DC の供給電圧低下をリアルタイムで監視し、通常のシャットダウンシーケンスをトリガーしてデータ安全を確保できます。

パッチ更新は必要ありません。

### 2.7 その他の電源供給スキーム {#27-other-power-supply-schemes}

電源損失が検出できない場合、コントローラはリセットできません。サポートリストにマークされているeMMC(UFS)デバイスをより高いリセット電圧を必要とする場合は推奨されません。

{% endraw %}
