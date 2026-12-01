---
title: ArmSoM の OTA 更新：Buildroot と Debian で異なる復旧計画
description: Sige5、Sige7、Forge1 向けに、署名・監視・復旧を備えた更新方式を設計します。Raspberry Pi や Jetson の更新ツールをそのまま使えるとは限りません。
translation_key: 015-ota-buildroot-debian-armsom
slug: ota-buildroot-debian-armsom
date: 2026-10-14
author: ArmSoM 編集部
category: production
products:
- Sige5
- Sige7
- Forge1
tags:
- OTA
- ビルドルート
- デビアン
- 安全なアップデート
- ArmSoM
keywords: ArmSoM OTAの更新、ビルドルートOTA、Debian RK3588
lang: ja
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

# ArmSoM の OTA 更新：Buildroot と Debian で異なる復旧計画

![OTAリリースゲート](/assets/015-ota-trust-chain.svg)

更新システムは製品の機能であり、シェル スクリプトではありません。 ArmSoM では、Sige ファミリ全体での Debian、Android、および Buildroot のサポートについて文書化していますが、Forge1 は Buildroot 指向です。したがって、イメージ形式、ブートローダー、ロールバックメカニズムは製品ごとに定義する必要があります。

## リリース時に定義する最低限の事項 {#a-minimal-release-contract}

カーネル、デバイス ツリー、ルート ファイル システム、ブートローダー構成、およびアプリケーションを一緒にバージョン管理します。 CI でアーティファクトに署名し、インストール前に検証し、正常なスロットまたは外部回復パスを保持します。失敗したブートからシリアル ログをキャプチャします。

```bash
sha256sum Image *.dtb rootfs.squashfs
printf '%s  %s\n' "$VERSION" "$(git rev-parse HEAD)" > release.manifest
```

このコマンドは証拠を生成するものであり、完全なセキュア ブート実装ではありません。キーのストレージ、ヒューズの状態、ブート ROM の動作、およびフィールド リカバリ ポリシーについては、ボード固有のレビューが必要です。

## 互換性の範囲 {#compatibility-boundary}

Raspberry Pi OTA ツールは、多くの場合、特定のブート パーティション レイアウトを想定しています。 Jetson 更新フローは、NVIDIA ブート コンポーネントを前提としています。 ArmSoM メディア、ブートローダー、および回復セマンティクスをマッピングせずに、どちらも再利用しないでください。

## 参考資料 {#references}

- [ArmSoM 開発者向けドキュメント](https://docs.armsom.org/)
- [Forge1 の製品資料](https://docs.armsom.org/zh/armsom-forge1)
- [シゲ家族の始まり](https://docs.armsom.org/sige-family-started)

## 公開前の確認 {#pre-publication-check}

- [ ] 更新中に停電をテストします。
- [ ] 正確な SKU でのロールバックと工場出荷時のリカバリを確認します。
- [ ] キーの所有権とサポート期間の想定を公開します。
