---
title: RK3576、RK3588およびRK3506Jの安全なブートの境界
description: シリコン機能、ブートローダーポリシー、製造管理を分離して、ArmSoM 製品の正確なセキュリティ主張を記述する方法。
translation_key: 016-secure-boot-boundary-rk35-rk3588
slug: secure-boot-boundary-rk35-rk3588
date: 2026-10-14
author: ArmSoM 編集部
category: production
products:
- Sige5
- Sige7
- Forge1
tags:
- セキュアブート
- RK3576
- RK3588
- Forge1
- セキュリティ
keywords: Rockchip安全なブートArm、RK3588セキュリティ、フォージ1
lang: ja
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

# RK3576、RK3588およびRK3506Jの安全なブートの境界

![セキュアなブートチェーン](/assets/016-secure-boot.svg)

「セキュア ブートのサポート」は、検証済みのチェーンに名前を付けない限り不完全です。 ROM、第 1 段階ローダー、U-Boot、カーネル、デバイス ツリー、およびルート ファイル システムは、それぞれ異なる署名と回復動作を持つことができます。

## 証拠テーブルを作成する {#build-an-evidence-table}

ArmSoM SKU ごとに、SoC、ブート メディア、ローダー ビルド、キー階層、ヒューズ状態、デバッグ ポリシー、および回復手順を記録します。 Raspberry Pi または Jetson Nano のドキュメントからセキュリティ プロパティを推測しないでください。トラストアンカーとツールが異なります。

```bash
cat /proc/cmdline
cat /proc/device-tree/compatible
dmesg | grep -iE 'verified|secure|rollback|avb'
```

これらの読み取りにより、実行時コンテキストが識別されます。これらは製品のヒューズ構成を証明するものではありません。プロビジョニングにはボードのマニュアルと Rockchip のセキュリティ ドキュメントを使用してください。

## 製品のポジショニング {#product-positioning}

Sige5 (RK3576) および Sige7 (RK3588) ターゲット適用範囲が広い Linux/Android の開発。 Forge1 (RK3506J) は造りの根が付いている産業制御を目標とします。 右の安全設計は更新の所有権、物理的なアクセスおよび耐用年数に、TOPS かコネクターの計算で決まります。

## 参考資料 {#references}

- [Sige5](https://docs.armsom.org/armsom-sige5)
- [Sige7](https://docs.armsom.org/armsom-sige7)
- [鍛冶1](https://docs.armsom.org/zh/armsom-forge1)

## 公開前の確認 {#pre-publication-check}

- [ ] 正確なブート チェーンとキーの所有者に名前を付けます。
- [ ] ラボのデバッグを運用ヒューズ ポリシーから分離します。
- [ ] 拒否されたイメージの後の回復を示します。
