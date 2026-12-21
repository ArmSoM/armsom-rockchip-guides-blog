---
title: RK3588 の電源リップル測定で電圧切り替えを除く方法
description: Sige7 や RK3588 搭載基板では、自動測定したピーク間電圧に二つの電源設定が含まれることがあります。電源名、接地、時間範囲を先に確認します。
excerpt: Sige7 や RK3588 搭載基板では、自動測定したピーク間電圧に二つの電源設定が含まれることがあります。電源名、接地、時間範囲を先に確認します。
translation_key: rk3588-ripple-dvfs-probe
slug: rk3588-ripple-dvfs-probe
lang: ja
date: '2026-12-14'
author: ArmSoM Editorial
category: power
products:
- Sige7
- CM7S
tags:
- RK3588
- DVFS
- VDD_LOGIC
image: /assets/fae-engineering-20261214/rk3588-ripple-dvfs-probe-en.webp
social_image: /assets/fae-engineering-20261214/rk3588-ripple-dvfs-probe-en.webp
social_image_alt: 二つの安定区間に分けて電圧切り替えを除きます。
---

## プローブの接地を短くする

回路図でチップ近くのデカップリングコンデンサと低電圧電源、GND を特定します。資料の目安は帯域 200 MHz、サンプル速度 1 GS/s 以上です。グランドスプリングでコンデンサ両端を測ります。同じ負荷とレンジでスパイクが減れば測定ループの誘導ノイズを疑います。

## 安定区間を分ける

0.80 V から 0.90 V への移行には 100 mV の段差があります。等しい長さの安定区間で Vpp を読み、過渡時のオーバーシュートは別に記録します。BSP の手順で対象を許容最高動作点に固定し、実周波数と温度を控えます。

```text
Vpp(A) = max(A) − min(A)
Vpp(B) = max(B) − min(B)
ΔV = 0.90 V − 0.80 V = 100 mV
```

![二つの安定区間に分けて電圧切り替えを除きます。](/assets/fae-engineering-20261214/rk3588-ripple-dvfs-probe-en.webp)

*二つの安定区間に分けて電圧切り替えを除きます。*

## 電源名を照合する

`VDD_LOGIC` の記載は RK3588 が ±5%、RK3588S が ±3% です。上下限を確認するには直流基準と最大・最小値が必要です。減衰比と帯域制限も残します。

仮に目標 0.90 V、許容差 ±5% なら範囲は 0.855～0.945 V です。0.88～0.92 V と 0.91～0.95 V の波形はどちらも 40 mVpp ですが、後者は上限を 5 mV 超えます。直流レベルも残す理由です。

**CM7S のキャリア入力で代用できますか？**

入力で分かるのはモジュール入口の状態です。コア電源にはモジュール内の測定点が必要です。

## 技術資料と関連記事

- Rockchip 电源纹波测试指南 V1.10 · p. 11, 17–18
- [ArmSoM Sige7](https://www.armsom.org/sige7) · [Sige7 ハードウェア資料](https://docs.armsom.org/armsom-sige7)
- [ArmSoM CM7S](https://www.armsom.org/cm7s) · [CM7S ハードウェア資料](https://docs.armsom.org/armsom-cm7s)
- [RK3588のハードウェア テスト報告書の読書:力、DDRおよびインターフェイス検証](/ja/articles/rk3588-hardware-test-report/)
