---
title: Radxa ROCK 5 のローカル DB で SSD の速度低下と SoC のクロック制限を切り分ける
description: シャーシの温度が上昇すると、データベースの応答が遅くなります。
excerpt: シャーシの温度が上昇すると、データベースの応答が遅くなります。熱源は、PCB に近い SoC または NVMe SSD である可能性があります。 ROCK 5 または Sige7 のストレージ テストでは、ディスク コントローラーと SoC の温度とスループットの変化をそれぞれ観察する必要があります。 CPU クーラーを交換するだけでは、永続的な書き込みの問題が解決するとは限りません。
translation_key: radxa-rock5-nvme-thermal-placement
slug: radxa-rock5-nvme-thermal-placement
lang: ja
date: '2026-12-03'
author: ArmSoM
category: storage
products:
- Sige7
tags:
- Radxa
- Sige7
- RK3588
image: /assets/rk3588/sige7.webp
---

熱源は、PCB に近い SoC または NVMe SSD である可能性があります。 ROCK 5 または Sige7 のストレージ テストでは、ディスク コントローラーと SoC の温度とスループットの変化をそれぞれ観察する必要があります。 CPU クーラーを交換するだけでは、永続的な書き込みの問題が解決するとは限りません。

## 同じタイムラインをカウント

SSD とドライバーがサポートしている場合は、nvme smart-log を使用して温度と関連する正常性情報を読み取り、SoC 温度、CPU 周波数、ストレージ待機時間、データベース送信時間を記録します。センサーの種類としきい値はデバイスによって異なり、さまざまなデバイスの温度値を直接使用してランク付けすることは適切ではありません。

## キャッシュの枯渇と熱影響の分離

クリーンなテストデータで、短時間書き込み、連続書き込み、冷却後の再テストを比較します。ディスクの内部高速キャッシュが使い果たされると、速度が段階的に低下する可能性があります。書き込み量とディスク残量を同じにして、エアダクトを交換した後に比較してください。証拠は最初のコピーよりも鮮明になります。

## ユーザーが実際に待った金額を記録します

トランザクション送信の長い分位点の時間消費とバックグラウンド クリーンアップ中の応答を指標として、ディスク モデル、ファームウェア、およびインストール場所も記録されます。両方の温度がレポートに記載されているため、メンテナンス チームはエア ダクトを交換するか、ストレージ構成を再選択するかを判断できます。

## 2 つの時系列セットを使用してボトルネックを分割する

| 観測組み合わせ | フォローアップ優先度チェック |
| --- | --- |
| SoC 周波数制限と安定したディスク温度 | CPU 側の負荷とマシン全体の熱放散 |
| ディスク書き込み速度が低下し続け、ディスク温度が上昇する | ディスクの放熱と温度制御 |
| ディスク温度は安定していますが、あるしきい値に達すると書き込み速度が遅くなります。 | キャッシュとディスクの残り容量 |

## ボードの技術資料

![ArmSoM Sige7](/assets/rk3588/sige7.webp)

- [ArmSoM Sige7 · ハードウェアとインターフェースの手引き](https://docs.armsom.org/ja/armsom-sige7) · [Sige7 · 製品ページ](https://www.armsom.org/sige7)
- [Radxa ROCK 5B 公式FAQ](https://docs.radxa.com/en/rock5/rock5b/faq)
- [Linux NVMe コマンドライン ツールとドキュメント](https://github.com/linux-nvme/nvme-cli)

## 関連する記事

- [Rockchip のビルドが次第に遅くなる原因を温度・メモリ・ストレージで切り分ける](/ja/articles/rockchip-build-slowdown-thermal-io/)
- [Orange Pi NAS で写真一覧だけ遅いとき Sige7 への移行前に測ること](/ja/articles/orange-pi-smb-fast-big-slow-small/)
