---
title: Radxa の 2 画面サイネージで再起動後も表示先を固定する
description: 発券端末の顧客画面と操作画面が同一機種であっても業務役割を交換することはできない。
excerpt: 発券端末の顧客画面と操作画面が同一機種であっても業務役割を交換することはできない。 ROCK 5B または Sige7 でデュアル スクリーン サイネージを構築する場合は、最初に役割が物理ポートによって決定されるか、特定のモニターに従うかを決定し、次にアプリケーションで同じルールを使用する必要があります。
translation_key: radxa-dual-display-connector-identity
slug: radxa-dual-display-connector-identity
lang: ja
date: '2026-12-03'
author: ArmSoM
category: media
products:
- Sige7
tags:
- Radxa
- Sige7
- RK3588
image: /assets/rk3588/sige7.webp
---

ROCK 5B または Sige7 でデュアル スクリーン サイネージを構築する場合は、最初に役割が物理ポートによって決定されるか、特定のモニターに従うかを決定し、次にアプリケーションで同じルールを使用する必要があります。

## まず識別に使用できる情報を収集します

システムによって公開されているコネクタ名、接続ステータス、および利用可能な EDID を読み取り、物理配線を記録します。同じモデルの画面には識別可能なシリアル番号がない場合があり、ホットプラグによって表示されるサーバー番号も変わる場合があります。 「コンピュータの電源を入れるたびに当てはまる」という前提を 1 つずつテストします。

## 3 つのシーケンスをそれぞれテストします

デュアル スクリーンを同時にオンにし、最初に画面 A を開いて、最初に画面 B を開いて、ログイン インターフェイス、アプリケーション ウィンドウ、タッチ デバイスのバインドを確認します。必要に応じて、テスト画面に目立つキャラクター名を表示します。ウィンドウは正しいが、タッチ コントロールが交換されている場合は、入力マッピングを個別に処理する必要があります。

## 現場に確認アクションを残す

パワーオンセルフテストでは「顧客画面」と「操作画面」が表示され、設置者が物理的な位置に応じてチェックします。画面が表示されない場合、アプリケーションは、顧客に内部操作インターフェイスが表示されないように、事前定義されたポリシーに従って待機、機能低下、または警告を発します。

## ボードの技術資料

![ArmSoM Sige7](/assets/rk3588/sige7.webp)

- [ArmSoM Sige7 · ハードウェアとインターフェースの手引き](https://docs.armsom.org/ja/armsom-sige7) · [Sige7 · 製品ページ](https://www.armsom.org/sige7)
- [Radxa ROCK 5B シリーズ ハードウェア インターフェイス](https://docs.radxa.com/en/rock5/rock5b/hardware-design/hardware-interface)
- [DRM KMS の多表示はRockchip RK3588 および RK3576 で持ち上がります](https://blog.armsom.org/ja/articles/007-drm-kms-multi-display/)

## 関連する記事

- [Orange Pi のサイネージでテレビ交換後に文字がぼやけたら EDID と出力モードを確認する](/ja/articles/orange-pi-signage-edid-fallback/)
- [Raspberry Pi の Chromium サイネージが Sige5 の起動時に黒画面になるとき](/ja/articles/pi-kiosk-wayland-startup/)
