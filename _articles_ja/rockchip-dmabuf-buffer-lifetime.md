---
title: Rockchip のゼロコピーパイプラインで DMA-BUF を返せるタイミング
description: ファイル記述子はモジュール間で同じバッファへの参照を渡すことができますが、すべてのユーザーが読み取りと書き込みを完了したことを意味するわけではありません。
excerpt: ファイル記述子はモジュール間で同じバッファへの参照を渡すことができますが、すべてのユーザーが読み取りと書き込みを完了したことを意味するわけではありません。カメラ、RGA、およびディスプレイが並行して動作する場合、バッファを取得キューに早めに戻すと、次のフレームでまだ表示されているデータが上書きされる可能性があります。
translation_key: rockchip-dmabuf-buffer-lifetime
slug: rockchip-dmabuf-buffer-lifetime
lang: ja
date: '2026-12-03'
author: ArmSoM
category: interfaces
products:
- Sige7
tags:
- Rockchip
- Sige7
- RK3588
image: /assets/rk3588/sige7.webp
---

カメラ、RGA、およびディスプレイが並行して動作する場合、バッファを取得キューに早めに戻すと、次のフレームでまだ表示されているデータが上書きされる可能性があります。

## 各バッファのライフサイクルを描画します

レコード取得の配信、インポート アクセラレータ、送信、完了、ダウンストリーム リリース、再エンキュー。非同期送信のリターンは、タスクが処理フローに入ったことを証明するだけです。現在の API の完了通知、同期フェンス、所有権契約を確認します。 CPU の読み取りおよび書き込みも、対応する同期要件に準拠する必要があります。

## シリアル番号を使用して再利用の機会を見つける

テストフレームに認識可能なパターンを付加し、バッファインデックスとサービスフレーム番号に従ってログを記録します。前のフレームのダウンストリーム完了前に同じバッファの次のエンキューが発生した場合、解放条件の修正が優先されます。バッファの数を増やすと発生頻度は減る可能性がありますが、競合状態は解消されません。

## コピー先の決定

処理速度の遅い消費者がスクリーンショットをたまにしか保存しない場合は、メインのコレクション プールを長期間占有するよりも、そのデータを個別にコピーした方が費用対効果が高い可能性があります。ゼロ コピーが安定した出力を提供できるように、ピーク メモリ、メイン チャネルのドロップ フレーム、およびテール レイテンシーを使用して変更を評価します。

## ボードの技術資料

![ArmSoM Sige7](/assets/rk3588/sige7.webp)

- [ArmSoM Sige7 · ハードウェアとインターフェースの手引き](https://docs.armsom.org/ja/armsom-sige7) · [Sige7 · 製品ページ](https://www.armsom.org/sige7)
- [Linux カーネル DMA-BUF の同期と共有](https://docs.kernel.org/driver-api/dma-buf.html)
- [Rockchip librga インターフェイスと制約](https://github.com/airockchip/librga)

## 関連する記事

- [Rockchip RK3576 の 2 系統カメラで必要なバッファ容量を計算する](/ja/articles/rk3576-camera-memory-budget/)
- [Rockchip でスナップショットの低速アップロードが録画を止めないようにする](/ja/articles/rockchip-snapshot-vs-recording-queue/)
