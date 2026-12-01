---
title: ArmSoM Sige5とCM5のNVMeストレージ:測定されたアップグレードパス
description: RK3576 PCIeストレージが起動、熱、アプリケーションレイテンシを変更し、なぜそれが保証されていないラズベリーPiまたはJetson交換。
translation_key: 012-nvme-storage-on-sige5-cm5
slug: nvme-storage-on-sige5-cm5
date: 2026-10-14
author: ArmSoM 編集部
category: storage
products:
- Sige5
- CM5
tags:
- RK3576
- NVMe
- Sige5
- CM5
- Raspberry Piの代替品
keywords: ArmSoM Sige5 NVMe、CM5 PCIe、RK3576の貯蔵
lang: ja
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

# ArmSoM Sige5とCM5のNVMeストレージ:測定されたアップグレードパス

![Sige5とCM5のNVMeストレージの決定フロー](/assets/012-nvme-storage.svg)

M.2ソケットは、ワークロードがストレージ・バウンドである場合にのみ便利です。ArmSoM Sige5はMキーPCIe 2.1レーンを文書化し、CM5は、キャリアを介してPCIe拡張を公開しています。これは、Raspberry Piアクセサリのエコシステムとは異なる提案であり、Jetson Nanoアプリケーションバイナリー互換ではありません。

## 移行による変更点 {#what-changes-in-a-migration}

eMMC または microSD をリカバリベースラインとして保持します。 ボードブートが確実に NVMe デバイスを追加し、アプリケーション I/O を `fio` だけでなく測定します。 RK3576 CPU、ファイルシステム、熱封筒、SSD コントローラーは、すべての影響レイテンシーを隠すことができます。 メンテナンスされた書き込み中に、クールなアイドルベンチマークは、スロットリングを隠すことができます。

```bash
lsblk -o NAME,MODEL,SIZE,TRAN,MOUNTPOINT
sudo fio --name=read4k --filename=/mnt/nvme/test.bin --size=512M \
  --rw=randread --bs=4k --iodepth=16 --direct=1 --runtime=30 --time_based
```

カーネル、ファイルシステム、SSDモデル、周囲温度、電源を録音します。 Raspberry Pi `config.txt` ストレージのレシピをコピーしないでください。 RK3576 デバイスツリーを検証し、ボードのマニュアルで起動します。

## 移行の決定 {#migration-decision}

デュアルギガビット Ethernet と、仕様に記載された 5～23 V 入力を備えた完成ボードが必要な場合は Sige5 を選びます。独自のキャリアボードと製品向けコネクター構成の利点が、キャリアボードの検証費用に見合う場合は CM5 を選びます。どちらも Jetson Nano をそのまま置き換えられる製品とは表現できません。CUDA／TensorRT を利用するソフトウェアは、Rockchip のユーザー空間や、必要に応じて RKNN へ移植する必要があります。

## 参考資料 {#references}

- [Sige5 の製品資料](https://docs.armsom.org/armsom-sige5)
- [CM5 の製品資料](https://docs.armsom.org/armsom-cm5)
- [ArmSoM 開発者向けドキュメント](https://docs.armsom.org/)

## 公開前の確認 {#pre-publication-check}

- [ ] ボード上の正確な M.2 配線またはキャリア リビジョンを確認してください。
- [ ] 生の FIO 出力を使用して、継続的な繰り返し測定を公開します。
- [ ] ストレージの互換性は電気的/ソフトウェア固有であり、普遍的なものではないことを述べます。
