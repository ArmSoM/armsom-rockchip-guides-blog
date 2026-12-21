---
title: 金属ケースに入れると Orange Pi 5B の Wi-Fi が切れるときのアンテナ検証
description: 金属筐体はアンテナ周囲の環境を変えます。
excerpt: 金属筐体はアンテナ周囲の環境を変えます。ワークステーションに設置した場合の信号は非常に良好ですが、マシン全体の受け入れに代わることはできません。 Orange Pi 5B または ArmSoM の無線拡張を伴う筐体を設計する場合は、まず特定の無線モジュールのアンテナ接続方法を確認し、全体の設計の一部としてアンテナの位置を考慮してください。
translation_key: orange-pi-5b-wifi-cabinet-antenna
slug: orange-pi-5b-wifi-cabinet-antenna
lang: ja
date: '2026-12-03'
author: ArmSoM
category: connectivity
products:
- Sige7
tags:
- Orange Pi
- Sige7
- RK3588
image: /assets/rk3588/sige7.webp
---

ワークステーションに設置した場合の信号は非常に良好ですが、マシン全体の受け入れに代わることはできません。 Orange Pi 5B または ArmSoM の無線拡張を伴う筐体を設計する場合は、まず特定の無線モジュールのアンテナ接続方法を確認し、全体の設計の一部としてアンテナの位置を考慮してください。

## 2 セットの比較可能なテストを実行する

アクセスポイント、周波数帯域、チャネル、距離、ボード姿勢を固定し、オープン状態とクローズ状態でそれぞれ信号、リトライ、連続送信性能を記録します。テスト中にクライアントが自動的に別のアクセス ポイントに切り替わらないようにします。 Wi-Fi アイコンの数を見るだけで、多くの再送信を簡単に見逃してしまう可能性があります。

## 位置変更を使用して推測を検証する

メーカーが許可するアンテナ設置場所、高速ケーブルから離れた場合のパフォーマンス、外部アンテナ ソリューションを比較します。 RF コネクタの作業を行う前に電源を切り、指定された数のアンテナとインピーダンスを維持してください。カバーを閉じたときにケーブルが挟まると、断続的な故障が発生する可能性があります。

## アセンブリを再現可能にする

組立説明書にアンテナの固定位置、ケーブルの向き、表紙の写真を記載します。予想される使用状況が最も弱い場所で実際のサービスを継続的に実行し、切断、再接続時間、およびアンアップロードされたデータの量を記録します。

## ボードの技術資料

![ArmSoM Sige7](/assets/rk3588/sige7.webp)

- [ArmSoM Sige7 · ハードウェアとインターフェースの手引き](https://docs.armsom.org/ja/armsom-sige7) · [Sige7 · 製品ページ](https://www.armsom.org/sige7)
- [Orange Pi 5B 公式ボードレベル構成](https://github.com/orangepi-xunlong/orangepi-build/blob/next/external/config/boards/orangepi5b.conf)
- [Linux Wireless の iw 使用法ドキュメント](https://wireless.docs.kernel.org/en/latest/en/users/documentation/iw.html)

## 関連する記事

- [移動中の Radxa ZERO 3W データロガーで Wi-Fi 切り替え時の通信断を測る](/ja/articles/radxa-zero3w-wifi-roam-loss-window/)
- [Radxa ZERO 3E と 3W：データロガーの接続は有線か無線か](/ja/articles/radxa-zero-3e-3w-field-network/)
