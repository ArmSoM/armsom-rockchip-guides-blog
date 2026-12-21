---
title: NanoPi のデュアル WAN でケーブルを抜く試験の次に確認すべきこと
description: メインの WAN ネットワーク ケーブルを抜くと、ローカル リンクがダウンしていることが確認されるだけです。
excerpt: メインの WAN ネットワーク ケーブルを抜くと、ローカル リンクがダウンしていることが確認されるだけです。現場でよくあるのは、光モデムとネットワーク ポートの両方がオンになっているにもかかわらず、上流のビジネス サービスに到達できないことです。 NanoPi マルチ WAN ゲートウェイを受け入れる場合は、リンク障害、上流障害、および幹線復旧後の状態を確認してください。
translation_key: nanopi-dual-wan-upstream-health
slug: nanopi-dual-wan-upstream-health
lang: ja
date: '2026-12-03'
author: ArmSoM
category: connectivity
products:
- Sige7
tags:
- FriendlyELEC
- Sige7
- RK3588
image: /assets/rk3588/sige7.webp
---

現場でよくあるのは、光モデムとネットワーク ポートの両方がオンになっているにもかかわらず、上流のビジネス サービスに到達できないことです。 NanoPi マルチ WAN ゲートウェイを受け入れる場合は、リンク障害、上流障害、および幹線復旧後の状態を確認してください。

## 「外部ネットワークは正常です」の意味を定義する

業務に応じて適切なヘルスチェック対象を複数選択し、検出頻度や障害数を制御し、単一の公共サービスの変動を回避します。回線の到達可能性、DNS の可用性、およびアプリケーション サービスの可用性を区別します。 2 つの回線が同じ優れた機器を共有している場合は、共通の障害点もマークする必要があります。

## 2 種類の会話をテストする

テスト環境で永続的な接続を確立し、定期的に新しい短いリクエストを開始します。パブリック ネットワーク出口を切り替えた後、アドレス変更により古い接続の再構築が必要になる場合があります。新しいリクエストが再開された時間と古いタスクが再開された時間は別々に記録する必要があります。アプリケーションが未完了の操作を安全に再試行できることを確認します。

## 往復ジッターを再テストする

幹線復旧後、すぐにスイッチバックされるかどうか、また境界状態での往復が頻繁に発生するかどうかを観察します。両方の WAN の実際の役割、健全性しきい値、切り替えウィンドウ、および手動処理が必要なタスクを文書化して、現場での「自動切り替え」が明確に期待できるようにします。

## ボードの技術資料

![ArmSoM Sige7](/assets/rk3588/sige7.webp)

- [ArmSoM Sige7 · ハードウェアとインターフェースの手引き](https://docs.armsom.org/ja/armsom-sige7) · [Sige7 · 製品ページ](https://www.armsom.org/sige7)
- [OpenWrt マルチ WAN とポリシー ルーティング](https://openwrt.org/docs/guide-user/network/wan/multiwan/mwan3)
- [FriendlyELEC NanoPi R6S マニュアル](https://wiki.friendlyelec.com/wiki/index.php/NanoPi_R6S)
- [OpenWrt mwan3 ソフトウェア パッケージ](https://github.com/openwrt/packages/tree/master/net/mwan3)

## 関連する記事

- [複数ポートの NanoPi で管理要求への応答が別のインターフェースに出る理由](/ja/articles/nanopi-policy-route-management-return/)
- [FriendlyWrt の SQM で最大速度が下がっても通話が安定する理由](/ja/articles/friendlywrt-sqm-loaded-latency/)
