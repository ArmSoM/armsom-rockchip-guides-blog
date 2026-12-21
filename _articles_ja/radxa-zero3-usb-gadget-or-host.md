---
title: Radxa ZERO 3 を PC につないでも給電だけのときに USB ロールとケーブルを調べる
description: コンピュータに新しいデバイスが表示されない場合は、ボードが損傷しているのではないかと最初に疑う必要はありません。
excerpt: コンピュータに新しいデバイスが表示されない場合は、ボードが損傷しているのではないかと最初に疑う必要はありません。 USB ペリフェラル モードには、正しいボード ポート、データ ケーブル、コントローラーの役割、および構成されたデバイス機能の組み合わせが必要です。 ZERO 3 のさまざまなインターフェイスの使用は、特定のボード図に従って確認する必要があります。
translation_key: radxa-zero3-usb-gadget-or-host
slug: radxa-zero3-usb-gadget-or-host
lang: ja
date: '2026-12-03'
author: ArmSoM
category: interfaces
products:
- Sige5
tags:
- Radxa
- Sige5
- RK3576
image: /assets/rk3576/sige5.webp
---

USB ペリフェラル モードには、正しいボード ポート、データ ケーブル、コントローラーの役割、および構成されたデバイス機能の組み合わせが必要です。 ZERO 3 のさまざまなインターフェイスの使用は、特定のボード図に従って確認する必要があります。

## 物理的な接続から始めましょう

既知のデータ送信ケーブルとコンピュータ ポートを使用して、ボード上の指定されたデバイス モードまたは OTG インターフェイスを識別します。電源ライトの点灯は、電力が供給されていることを証明するだけです。固定ホスト ポートに接続され、両端がホストとして使用されている場合、コンピュータは当然ながら USB 周辺機器を列挙しません。

## システムがエクスポートする内容を確認する

シリアル ポートやネットワーク デバイスなど、必要なガジェット機能が現在のシステムで有効になっているかどうかを確認します。デバイスコントローラーのドライバーを読み込んだだけでは、コンピューターが認識できる機能が自動的に生成されるとは限りません。ボードレベルのドキュメントに従ってテスト イメージを検証し、コンピュータのデバイス リストを使用して実際のタイプを確認します。

## 両端の合格結果を明確にする

対象が USB ネットワークの場合は、両端のネットワークインターフェースとアドレスをそれぞれ確認し、サービスリクエストを送信してください。コンピュータのプラグイン プロンプトが聞こえても、データ サービスが完了したことを意味するわけではありません。納品書にはラインモデル、ポート写真、ボードモード、ホストシステムを記載してください。

## ボードの技術資料

![ArmSoM Sige5](/assets/rk3576/sige5.webp)

- [ArmSoM Sige5 · ハードウェアとインターフェースの手引き](https://docs.armsom.org/ja/armsom-sige5) · [Sige5 · 製品ページ](https://www.armsom.org/sige5)
- [Radxa ZERO 3 シリーズ ハードウェア インターフェイス](https://docs.radxa.com/en/zero/zero3/hardware-design/hardware-interface)
- [Linux カーネル USB ドキュメント](https://docs.kernel.org/driver-api/usb/index.html)

## 関連する記事

- [Orange Pi 5B の USB 周辺機器が Sige7S で同時に使えるか確かめる](/ja/articles/orange-pi-5b-to-sige7s-usb-layout/)
- [Radxa の USB-C モニターに信号がないとき映像・給電・タッチを順に調べる](/ja/articles/radxa-usbc-monitor-no-signal/)
