---
title: Rockchipのアンドロイド工場リセット保護
description: Rockchipのアンドロイド工場リセット保護
excerpt: Rockchipのアンドロイド工場リセット保護
translation_key: 257-rockchip-android-factory-reset-protection
slug: 257-rockchip-android-factory-reset-protection
lang: ja
date: '2026-10-26'
author: ArmSoM 編集部 · Rockchip 資料に基づく
category: android
products: []
tags:
- Rockchip
- ArmSoM
- アンドロイド
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

# Rockchipのアンドロイド工場リセット保護

完全な技術的なページ 6 バイリンガル RK-SM-YF-206 V1.0. Android 8.1以降は、現在の互換性保証ではなく、歴史上のソーススコープです。 中国語/英語は、ソースの通路を追って、ロシア語/ドイツ語は完全な翻訳です。 中国語の資格者「アカウント所有者以外の者」は、他の言語で明示的に保持されます。 技術的な数字/テーブルは存在しません。 カバーの日付、免責者、連絡先、聴衆および修正履歴は削除されます。 フラッシュ、セキュリティ設定の変更、ハードウェアテストは行いません。

安全・監査:FRPは、不正なデバイス使用から保護します。 ミスックファクトリー・リターン・ステートメントは、歴史あるソース素材としてのみ保持され、万能な方法ではありません。アカウント検証バイパスの手順は供給または拡張されません。 口座の回復は、所有者主導の公式の回復または認定サービスを使用する必要があります。 点滅はデータを消去し、保護に影響を与える可能性があります。 セクション 2.1 不満を言及, しかし、体はのみ虚偽の→trueの有効化を示しています; 欠落の不満の手順は発明されていません. 2 番目の “Google サービスと frp オーバーレイ” 行は、ソースの # を欠いて、保持されます。, 有効なスタンドアローンはステートメントを作る. GMS の要件と参照ファイル名は残っています。

<!-- source:bilingual p6 unit:0 -->

## 1 概要 {#1-overview}

<!-- source:bilingual p6 unit:1 -->

こちらのドキュメントでは、Android FRP のカスタマイズをGoogle Factory Reset Protection に対応しております。 有効にすると、Googleアカウントがサインインされ、アカウント所有者以外の誰かがボタンの組み合わせを使用して回復に入り、工場出荷時リセットを実行し、Wi-Fiの欠如やGoogleアカウントにログインできないと、セットアップウィザードの完了が防止されます。

<!-- source:bilingual p6 unit:2 -->

エラーをフラッシュするソースは、工場復帰の回復のためにユーザーアカウントをフォーマットすることができます。

<!-- source:bilingual p6 unit:3 -->

クイックユースは、第2章「クイックスタート」を参照してください。

<!-- source:bilingual p6 unit:4 -->

## 2 クイックスタート方式 {#2-quick-start-method}

<!-- source:bilingual p6 unit:5 -->

### 2.1 有効化および無効化 {#21-enable-and-disable}

<!-- source:bilingual p6 unit:6 -->

ここに記載されているFRP機能は、GMS(Googleサービスフレームワーク)が必要です。 それ以外の要件については、必要な機能をカスタマイズし、変更するために[FactoryResetProtectionforPartners.pdf]を参照してください。

<!-- source:bilingual p6 unit:7 -->

メソッドを有効にする:device/rockchip/rk3xxx/BoardConfig.mk で次の2つの値を変更します。

<!-- source:bilingual p6 unit:8 -->

```text
#Google Service and frp overlay
BUILD_WITH_GOOGLE_MARKET := false
BUILD_WITH_GOOGLE_FRP := false
```

<!-- source:bilingual p6 unit:9 -->

に:

<!-- source:bilingual p6 unit:10 -->

```text
Google Service and frp overlay
BUILD_WITH_GOOGLE_MARKET := true
BUILD_WITH_GOOGLE_FRP := true
```

<!-- source:bilingual p6 unit:11 -->

FRPを有効化。

{% endraw %}
