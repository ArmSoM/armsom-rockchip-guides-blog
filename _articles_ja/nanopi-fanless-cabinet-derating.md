---
title: ファンレス FriendlyELEC ゲートウェイを制御盤内で熱試験する
description: 金属シェルが熱を放散できるという事実は、密閉された電気キャビネット内の熱を奪うのに十分な温度差が依然として存在することを意味するものではありません。
excerpt: 金属シェルが熱を放散できるという事実は、密閉された電気キャビネット内の熱を奪うのに十分な温度差が依然として存在することを意味するものではありません。 NanoPi または ArmSoM 産業用端末を選択する場合は、筐体内の温度、隣接する熱源、設置方向、連続使用時間を把握した上で、長期負荷テストを設定してください。
translation_key: nanopi-fanless-cabinet-derating
slug: nanopi-fanless-cabinet-derating
lang: ja
date: '2026-12-03'
author: ArmSoM
category: power
products:
- Forge1
tags:
- FriendlyELEC
- Forge1
- RK3506J
image: /assets/rk3506/forge1.webp
---

NanoPi または ArmSoM 産業用端末を選択する場合は、筐体内の温度、隣接する熱源、設置方向、連続使用時間を把握した上で、長期負荷テストを設定してください。

## 実際の熱源に近づけてテストしましょう

最終エンクロージャ、取り付けブラケット、ケーブルを使用して、近くの電源やその他の機器によって発生する熱の影響を防ぎます。キャビネット環境、SoC、および必要な保管温度を個別に記録します。チップのジャンクション温度、ケース表面温度、および製品の公称周囲温度は異なる量であり、直接置き換えることはできません。

## ビジネス負荷を安定したレベルまで実行する

実際の転送、ロギング、暗号化、またはネイティブ アプリケーションを組み合わせて実行し、時間の経過に伴う頻度、エラー数、およびソフトウェア応答の変化を観察します。短期的な高スコアと長期的に安定した処理能力は分けて記録する必要があります。環境の温度が上昇し続ける場合は、テストを延長するか、熱放散を再調整する必要があります。

## 観察に基づいてどこを変更するかを決定する

キャビネット内全体の温度が高すぎる場合は、キャビネットの換気または熱源の位置を改善することを優先する必要があります。ケースが冷えていて SoC が熱い場合は、熱接点を再度確認してください。合格条件を発表する際には、実際に測定された構成と動作条件がリストされますが、1 回のテストに基づいて工業用温度範囲全体を保証することはできません。

## ボードの技術資料

![ArmSoM Forge1](/assets/rk3506/forge1.webp)

- [ArmSoM Forge1 · ハードウェアとインターフェースの手引き](https://docs.armsom.org/ja/armsom-forge1) · [Forge1 · 製品ページ](https://www.armsom.org/product-page/forge1)
- [FriendlyELEC NanoPi R6S マニュアル](https://wiki.friendlyelec.com/wiki/index.php/NanoPi_R6S)
- [Linux カーネル温度制御インターフェイス](https://docs.kernel.org/driver-api/thermal/sysfs-api.html)

## 関連する記事

- [Rockchip のビルドが次第に遅くなる原因を温度・メモリ・ストレージで切り分ける](/ja/articles/rockchip-build-slowdown-thermal-io/)
- [Radxa のファンが回っても冷えないときの PWM 制御と回転数の確認](/ja/articles/radxa-fan-pwm-tach-verification/)
