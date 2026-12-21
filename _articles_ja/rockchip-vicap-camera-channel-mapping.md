---
title: 再起動でカメラ映像が入れ替わるときの VICAP チャンネル対応表
description: 前後の映像が逆になったら、各レンズに目印を付けます。入力からアプリの表示枠まで追うと、対応が変わった場所を特定できます。
excerpt: 前後の映像が逆になったら、各レンズに目印を付けます。入力からアプリの表示枠まで追うと、対応が変わった場所を特定できます。
translation_key: rockchip-vicap-camera-channel-mapping
slug: rockchip-vicap-camera-channel-mapping
lang: ja
date: '2026-12-18'
author: ArmSoM Editorial
category: camera
products:
- AIM7
tags:
- VICAP
- V4L2
- Camera
image: /assets/fae-engineering-20261218/rockchip-vicap-camera-channel-mapping-en.webp
social_image: /assets/fae-engineering-20261218/rockchip-vicap-camera-channel-mapping-en.webp
social_image_alt: ノード番号が変わってもレンズの目印で映像を追跡できます。
---

## 目で判別できる印を置く

各カメラに A〜D のカードを映し、順番にレンズを覆います。コネクタ、ブリッジの出力パッド、仮想チャンネル VC、VICAP エンティティ、映像ノード、表示枠を記録します。資料は多入力ブリッジの例です。AIM7 のキャリアで独立センサーを使う場合は実機の構成に合わせます。

## 有効なリンクをたどる

権限と v4l-utils のある評価環境ですべてのメディアグラフを列挙します。センサーやブリッジからキャプチャー側まで追い、`/dev/video3` を対応するノードに置き換えます。形式、サイズ、プレビューの文字を確認します。検出順で番号は変わります。

```bash
v4l2-ctl --list-devices
for graph in /dev/media*; do
    [ -e "$graph" ] && media-ctl -d "$graph" -p
done
v4l2-ctl -d /dev/video3 --all
v4l2-ctl -d /dev/video3 --list-formats-ext
```

![ノード番号が変わってもレンズの目印で映像を追跡できます。](/assets/fae-engineering-20261218/rockchip-vicap-camera-channel-mapping-en.webp)

*ノード番号が変わってもレンズの目印で映像を追跡できます。*

## コールドブートを 2 回比較する

ノード名だけが変わる場合は起動時に構成から解決します。直接取得した映像が正しく Android の表示だけが逆なら、Camera ID と枠の対応を見直します。結果には基板の版も残します。

例えば入口 A が VC0 と CIF 0 を通り、初回は `/dev/video3`、次回は `/dev/video7` に現れます。どちらの記録にも A が映るならデバイス名が変化したと分かります。

**映像が来ない場合は？**

入力形式とケーブルを固定し、リンクの形式、フレームレート、クロックを確認します。同時取得時だけ失敗するなら帯域とブリッジのタイミングも調べます。

## 技術資料と関連記事

- Rockchip · Multi Channel Camera V1.2.0 · RK-KF-YF-296 · p. 5, 16–19, 21–22
- [ArmSoM AIM7](https://www.armsom.org/aim7) · [AIM7 ハードウェア資料](https://docs.armsom.org/armsom-aim7)
- [ArmSoMAIM7の4カメラプレビュー:RK3588ビジョンプロトタイプ](/ja/articles/armsom-aim7-four-camera-preview/)
- [Linux · V4L2 device names](https://docs.kernel.org/userspace-api/media/v4l/open.html)
