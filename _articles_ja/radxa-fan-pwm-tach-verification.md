---
title: Radxa のファンが回っても冷えないときの PWM 制御と回転数の確認
description: ファンが通電されて回転するということは、モーターに電力が供給されていることを意味するだけです。
excerpt: ファンが通電されて回転するということは、モーターに電力が供給されていることを意味するだけです。速度制御は、ファンのタイプ、インターフェイス定義、駆動戦略、エアフローの方向にも依存します。 ROCK 5B または Sige7 ファンを購入するときは、電圧、ソケット ピンの順序、および正確なボード タイプに基づいてファンが速度測定または速度調整をサポートしているかどうかを確認する必要があります。
translation_key: radxa-fan-pwm-tach-verification
slug: radxa-fan-pwm-tach-verification
lang: ja
date: '2026-12-03'
author: ArmSoM
category: power
products:
- Sige7
tags:
- Radxa
- Sige7
- RK3588
image: /assets/rk3588/sige7.webp
---

速度制御は、ファンのタイプ、インターフェイス定義、駆動戦略、エアフローの方向にも依存します。 ROCK 5B または Sige7 ファンを購入するときは、電圧、ソケット ピンの順序、および正確なボード タイプに基づいてファンが速度測定または速度調整をサポートしているかどうかを確認する必要があります。

## 制御とフィードバックを 2 つの列に分割

ボードが出力できる制御信号、ファンが受け入れることができる入力、および速度フィードバックがあるかどうかを確認します。 2 線式、3 線式、および 4 線式ファンにはさまざまな機能があり、ワイヤの色だけでは判断できません。速度フィードバックがない場合は、他の方法を使用して速度または温度の応答を観察します。

## 温度制御曲線の 2 つの区間を確認します

コールドスタート中のファンの低速動作に注意し、固定負荷を実行して、加熱後に回転速度が変化するかどうかを観察します。回転速度が上がっても温度が高い場合は、ラジエーターの接触部や空気の入口と出口の経路を確認してください。制御値が変化しても速度が変わらない場合は、ピン、ファン仕様、ドライブを確認してください。

## 失速を発見できるようにする

管理されたテストでは、システムがファン障害をどのように報告するかを確認し、プロセッサーの周波数制限とアラームが設計どおりに発生するかどうかに注意を払います。完全な機械テストフォームには、周囲温度、ケーシングの状態、負荷、および制御とフィードバックのそれぞれの証拠を示す必要があります。

## ボードの技術資料

![ArmSoM Sige7](/assets/rk3588/sige7.webp)

- [ArmSoM Sige7 · ハードウェアとインターフェースの手引き](https://docs.armsom.org/ja/armsom-sige7) · [Sige7 · 製品ページ](https://www.armsom.org/sige7)
- [Radxa ROCK 5B シリーズ ハードウェア インターフェイス](https://docs.radxa.com/en/rock5/rock5b/hardware-design/hardware-interface)
- [Linux カーネル温度制御インターフェイス](https://docs.kernel.org/driver-api/thermal/sysfs-api.html)

## 関連する記事

- [Rockchip のビルドが次第に遅くなる原因を温度・メモリ・ストレージで切り分ける](/ja/articles/rockchip-build-slowdown-thermal-io/)
- [ファンレス FriendlyELEC ゲートウェイを制御盤内で熱試験する](/ja/articles/nanopi-fanless-cabinet-derating/)
