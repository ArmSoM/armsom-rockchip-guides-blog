---
title: Orange Pi のサイネージでテレビ交換後に文字がぼやけたら EDID と出力モードを確認する
description: 同じ Web ページのセットは、コンピュータのモニタでは鮮明ですが、TV に接続するとぼやけてしまいます。
excerpt: 同じ Web ページのセットは、コンピュータのモニタでは鮮明ですが、TV に接続するとぼやけてしまいます。これは、出力モード、テレビのズーム、ブラウザの比率の変更が原因である可能性があります。まず、Orange Pi が読み取ったモードと実際の画面のタイミングを比較し、Web ページのフォント サイズを変更します。このテストは、ArmSoM ダッシュボードに展開するときに使用できます。
translation_key: orange-pi-signage-edid-fallback
slug: orange-pi-signage-edid-fallback
lang: ja
date: '2026-12-03'
author: ArmSoM
category: media
products:
- Sige5
tags:
- Orange Pi
- Sige5
- RK3576
image: /assets/rk3576/sige5.webp
---

これは、出力モード、テレビのズーム、ブラウザの比率の変更が原因である可能性があります。まず、Orange Pi が読み取ったモードと実際の画面のタイミングを比較し、Web ページのフォント サイズを変更します。このテストは、ArmSoM ダッシュボードに展開するときに使用できます。

## 参照画面の保存

細い線のグリッド、単一ピクセルの境界線、実際のフォント サイズのテキストを用意し、それぞれ 2 つの画面に表示します。 DRM コネクタのステータス、選択可能なモード、および現在のデスクトップ出力モードを表示します。コネクタが 1080p としてリストされているからといって、デスクトップが現在 1080p を出力していることを意味するわけではありません。

## 誰がスケーリングを行ったかを調べてください

画面の 4 つの境界線のうちの 1 つが切れている場合は、TV のオーバースキャンまたは画質モードを確認してください。境界線はそのままでもテキストがぼやけている場合は、デスクトップのズーム、ブラウザのズーム、パネルのネイティブ解像度を比較してください。中間アダプターを経由する場合は、もう一度直接接続の比較を実行します。

## 停電シーケンスを受け入れに組み込む

最初に画面を開いてからボードを開き、最初にボードを開いて次に画面を 1 回ずつ開き、再交渉モードを記録します。モールが統一停電から復旧したとき、2 つのデバイスは同時に準備が整うことはありません。このシーケンスをテストすることは、Web ページを繰り返し更新するよりも現場に近いものになります。

## DRM インターフェイスとモードのリストを表示する

~~~sh
ls /sys/class/drm/
cat /sys/class/drm/card*-*/status
~~~

## ボードの技術資料

![ArmSoM Sige5](/assets/rk3576/sige5.webp)

- [ArmSoM Sige5 · ハードウェアとインターフェースの手引き](https://docs.armsom.org/ja/armsom-sige5) · [Sige5 · 製品ページ](https://www.armsom.org/sige5)
- [Orange Pi 5 Plus 公式ボードレベル構成](https://github.com/orangepi-xunlong/orangepi-build/blob/next/external/config/boards/orangepi5plus.conf)
- [DRM KMS の多表示はRockchip RK3588 および RK3576 で持ち上がります](https://blog.armsom.org/ja/articles/007-drm-kms-multi-display/)

## 関連する記事

- [Raspberry Pi の Chromium サイネージが Sige5 の起動時に黒画面になるとき](/ja/articles/pi-kiosk-wayland-startup/)
- [Radxa の 2 画面サイネージで再起動後も表示先を固定する](/ja/articles/radxa-dual-display-connector-identity/)
