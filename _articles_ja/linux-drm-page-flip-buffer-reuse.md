---
title: DRM/KMS のダブルバッファーで古い画面を描き直せるのはいつか
description: 一つの CRTC、一つのプレーン、独立した二つのバッファーを例に、フリップ完了イベントで所有権を管理します。
excerpt: 一つの CRTC、一つのプレーン、独立した二つのバッファーを例に、フリップ完了イベントで所有権を管理します。
translation_key: linux-drm-page-flip-buffer-reuse
slug: linux-drm-page-flip-buffer-reuse
lang: ja
date: '2026-12-08'
last_modified_at: '2026-12-10'
author: ArmSoM Editorial
category: media
products: []
tags:
- DRM
- KMS
- page flip
image: /assets/engineering-notes-d-20261208/linux-drm-page-flip-buffer-reuse-en.webp
social_image: /assets/engineering-notes-d-20261208/linux-drm-page-flip-buffer-reuse-en.webp
social_image_alt: 通常のフリップで A から B に切り替わり、対応する完了イベントの後に A を再利用します。
---

## 二枚の状態を分ける

A を表示中で B の描画が完了したとします。DRM_MODE_PAGE_FLIP_EVENT を指定し、垂直帰線に同期する通常の B へのフリップを要求します。成功の戻り値は受理されたことを示します。この時点で A に書くと表示中の画素が、B に書くと次の画面が変わり得ます。

## 完了イベントで引き渡す

要求にフレーム番号を対応付け、対象要求と CRTC の完了イベントを処理します。この例では B が表示元になり、A を描画用に戻せます。二枚が独立したメモリであることが前提です。他の CRTC やプレーン、処理機器が使っていればそちらの解放も待ちます。

![通常のフリップで A から B に切り替わり、対応する完了イベントの後に A を再利用します。](/assets/engineering-notes-d-20261208/linux-drm-page-flip-buffer-reuse-en.webp)

*通常のフリップで A から B に切り替わり、対応する完了イベントの後に A を再利用します。*

```text
t0     scanout(A)     render(B) complete
t1     flip(B, event requested) -> accepted
t2     flip-complete(B, same CRTC)
t3     render(A)
```

## 時々起こるティアリングを調べる

要求番号、バッファー ID、戻り値、イベント受信時刻、A への次の書き込みを記録します。イベントより先に書いていれば所有権の管理を見直します。60 Hz の一周期は約 16.67 ms ですが、更新に間に合わない場合もあるため固定時間の待機では判定できません。

要求に失敗したら A は表示中のままにし、エラーと本当に受理済みの要求を記録します。失敗時にもインデックスを進めると、次のフレームで初めて画面の乱れが出る場合があります。

**二つのページフリップのログが交互に出たら、どちらが完了したと分かる？**

投入時に要求番号、CRTC、旧バッファ、新バッファを記録し、コールバックにも同じ番号を対応付けます。「flip done」しか出ない場合は、描画スレッドにバッファを返す判断に使う前に識別情報を追加します。

## 技術資料と関連記事

- [Linux · KMS page flipping](https://docs.kernel.org/gpu/drm-kms.html)
- [Linux · DRM userspace API](https://docs.kernel.org/gpu/drm-uapi.html)
- [DRM KMS の多表示はRockchip RK3588 および RK3576 で持ち上がります](/ja/articles/007-drm-kms-multi-display/)
