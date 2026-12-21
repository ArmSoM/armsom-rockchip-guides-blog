---
title: Sige7 の SSD は異常終了したのか。NVMe SMART の差分を読む
description: Sige7 NAS の停止前後で同じ SSD を特定し、記録された変化を読み取る。
excerpt: Sige7 NAS の停止前後で同じ SSD を特定し、記録された変化を読み取る。
translation_key: sige7-nvme-smart-counter-deltas
slug: sige7-nvme-smart-counter-deltas
lang: ja
date: '2026-12-08'
author: ArmSoM Editorial
category: linux
products:
- Sige7
tags:
- Sige7
- NVMe
- SMART
image: /assets/engineering-notes-20261208/sige7-nvme-smart-counter-deltas.webp
social_image: /assets/engineering-notes-20261208/sige7-nvme-smart-counter-deltas-share.webp
social_image_alt: 同じ NVMe コントローラーで取得した 2 回の SMART の差分例
---

異常終了の累計が 17 回でも、以前使っていたホストで増えた可能性があります。調べたい期間の前後に記録を取り、その間の増分を求めます。

## 同じコントローラーを特定する

nvme list で型番とシリアル番号を控えます。SMART と一緒に時刻、ファームウェア、電源の条件を保存します。再起動後にデバイス名が変わる場合があるため、シリアル番号で照合します。温度の単位を含む元の JSON も残します。

```bash
nvme list
date -Is
sudo nvme smart-log /dev/nvme0 -o json > smart-before.json
# t1
nvme list
date -Is
sudo nvme smart-log /dev/nvme0 -o json > smart-after.json
jq '{unsafe_shutdowns,media_errors,num_err_log_entries}' smart-{before,after}.json
```

![同じ NVMe コントローラーで取得した 2 回の SMART の差分例](/assets/engineering-notes-20261208/sige7-nvme-smart-counter-deltas.webp)

## 増分の意味を読む

たとえば unsafe_shutdowns が 17 から 18 に増え、media_errors は 0 のままなら、SSD が異常終了を 1 回記録し、媒体エラー数には増加がありません。電源の故障箇所やファイルの健全性は別途調べます。

before と after は時間を空けて取得し、その都度対象を確認します。外付け試験用 SSD と内蔵 SSD の記録は、JSON の項目が同じでも差分比較には使えません。

## ホスト側の記録と突き合わせる

対象期間の再起動と NVMe タイムアウトをカーネルログで確認します。エラーログにはコマンドのエラーも含まれます。重要ファイルは既知のチェックサムと比較し、正常な停止と起動の後に次回の基準値を保存します。

![ArmSoMNAS の事例で紹介した Sige7 ポータブル NAS](/assets/armsomnas-case/compact-desktop.webp)

## 技術資料と関連記事

- [ArmSoM Docs · Sige7](https://docs.armsom.org/armsom-sige7)
- [nvme-cli · nvme-smart-log](https://github.com/linux-nvme/nvme-cli/blob/master/Documentation/nvme-smart-log.txt)
- [libnvme · SMART / Health Information](https://github.com/linux-nvme/libnvme/blob/master/doc/rst/types.rst)
- [ArmSoM Sige7: コミュニティテストと実践的なRK3588プロジェクト](/ja/articles/armsom-sige7-community-linux-projects/)
