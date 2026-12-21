---
title: H618インターフェイス:USB、HDMI、イーサネットおよびESDのレイアウト
description: 'H618 インターフェイス: USB、HDMI、イーサネットおよび ESD のレイアウト — ソースコードベースの回路制約、パラメーター、検証。'
excerpt: H618インターフェイス:USB、HDMI、イーサネットおよびESDのレイアウト
translation_key: h618-interfaces-esd-layout
slug: h618-interfaces-esd-layout
lang: ja
date: '2026-11-10'
author: ArmSoM 編集部
category: production
products: []
tags:
- H618
- ハードウェア設計
- オールウィンター
image: /assets/localized/figures/en/bd039eecac4e61889b73.webp
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

# H618インターフェイス:USB、HDMI、イーサネットおよびESDのレイアウト

プラットフォーム参照用のソースコードベースのハードウェア設計トピックです。対応するArmSoMボードは確認できません。 パラメータは、ArmSoM測定ではなく、ソース参照です。 シリコンリビジョン、PCB、SDK/BSP、カーネル、ファームウェア、周辺仕様を実装前にチェックします。

**設計V1.0 §1.7–1.13、§2.6–2.15; PDF 10–13、17–21; PCBのチェックリストV1.0**

## USB および表示インターフェイス {#usb-and-display-interfaces}

USB0は、OTG/flashingをサポートしており、USB1とUSB3はホストです。 ポート番号3はUSB3.0を意味しません。 デフォルトで低限の電流制限を有効にし、ホスト電源だけアクティブにします。 同じソースページは、TVSの容量の≤4pFと≤0.33pFの両方を規定しています。 任意の普遍的な限界を選択することではなく、意図したネットを明確にします。 HDMIはIC/CECレベルシフトを含みます。5Vで低ドロップショットキーを使用して、バックフィードを防ぎ、4.75Vの下落を避けます。 CVBSは、0805 75Ωのシャントと地面シールドルーティングを使用して電流出力されます。

## ネットワーク、Wi-Fi、オーディオ {#networking-wi-fi-and-audio}

イーサネットの高圧コンデンサーは変圧器の下の跡そして銅を禁止する0805 75Ω抵抗器が付いている少なくとも1206および2kVです。 ガイドは、チェックリストが少なくとも2mmを言う間、>50mil高/低電圧の分離を必要とします。厳しいレビュー項目を保持し、エンクロージャを確認してください。 Wi-Fi IO を PG にマッチします。SDIO クロック参照は 33Ω と 5.6pF です。 Bluetooth のウェイクは、適切な常時供給を必要とします。 RFは、より広く、より50Ω、よりよく <6cm>3mm エッジ、枝や層の変更なし、地面は0.5〜1mmを介して。 可聴周波AVCCは≥25milです;VRA1/2 ≥10milおよび≤300mil;DDRの騒音からラインアウトを分けて下さい。

## ESDと熱経路を一緒に確認 {#review-esd-and-thermal-paths-together}

少なくとも1つの連続的な地上層を保って下さい。 コネクター、内部回路の先の、少なくとも3つの地面のビアが付いている保護を、置いて下さい。 RESET/NMI/Clockはエッジとエッジグラウンド銅から≥5mmを維持します。 CPU / DDR / crystalsは、露出した金属ポートから≥20mmを維持します。そうしないとシールドを検討してください。 SoC リセットは 1nF 参照を使用します。周辺リセットは 1–100nF を使用し、変更できないルールはありません。 地上に少なくとも3Hの力平面を引込めて下さい。 中央熱は参照10-12milの穴および30-40milピッチを通します;熱源を配し、>2cm PMU/SoCの参照間隔を使用します。 製品の熱・EMC試験は、必要なままです。

## 変数参照 {#parameter-reference}

| アイテム | ソース参照 |
| --- | --- |
| USBルーティング | 90Ω;長さ <4000mil;ビアス ≤2;クリアランス >10mil |
| HDMIルーティング | 90～100Ω; 対比 <10mil; 対面 <100mil; 長 <3000mil |
| SDカードルーティング | 50Ω;データにCLK <500mil; SoCの300mil内のCLK抵抗器 |

## 参照図 {#reference-figures}

これらは、元の中国図ラベルを保持するページキャプチャです。 マッチング英語のエディションが見つかりませんでした。中国語のオリジナルを4言語で使用しています。 テキストパラメータと手順はコピー可能であり、サポートチェックをキャプチャします。 ページの数字は、物理的なPDFページです。

[![H618インターフェイス:USB、HDMI、イーサネットおよびESDのレイアウト・H618設計・PDF 12](/assets/localized/figures/en/bd039eecac4e61889b73.webp)](/assets/localized/figures/en/bd039eecac4e61889b73.webp)

[![H618 インターフェイス: USB、HDMI、イーサネットおよびESD のレイアウト · H618-設計 · PDF 21](/assets/localized/figures/en/fe32f8d4bc74c00f805d.webp)](/assets/localized/figures/en/fe32f8d4bc74c00f805d.webp)

## ArmSoMプラットフォームの選択 {#choosing-an-armsom-platform}

ArmSoM プロジェクトでは、公式製品やドキュメントからプラットフォームを選択し、プロセッサ、インターフェイス、ソフトウェアのサポートを新たに確認します。 A733/H618回路は、別のSoCに仮定して転送されません。

- [ArmSoM](https://www.armsom.org/)
- [ArmSoM Docs](https://docs.armsom.org/)

## シリーズ読書 {#series-reading}

- [H618 最小システム: AXP313A、24MHz クロックとブート選択](/ja/articles/h618-power-clock-boot-design/)
- [H618 DDR と eMMC: テンプレート、インピーダンス、PCB レビュー](/ja/articles/h618-dram-emmc-pcb-design/)
- [H618 立ち上げ・安定性:書き込み、DDRおよび故障分離](/ja/articles/h618-bringup-stability-validation/)
- [H618・シリーズ指数](/ja/articles/h618-hardware-design-series/)
