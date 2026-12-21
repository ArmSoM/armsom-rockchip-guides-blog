---
title: ArmSoM CM5 で RetroArch：RK3576 を使ったレトロゲーム端末の構築
description: Debian 12 を搭載した ArmSoM CM5 開発キットで Falling、GBAtris、Snake を試します。実機デモと、開発元のソースを使った RetroArch のビルド手順を紹介します。
excerpt: Debian 12 を搭載した ArmSoM CM5 開発キットで Falling、GBAtris、Snake を試します。実機デモと、開発元のソースを使った RetroArch のビルド手順を紹介します。
translation_key: armsom-cm5-retroarch
slug: armsom-cm5-retroarch
lang: ja
date: 2026-10-27
author: ArmSoM
category: projects
products:
- CM5
tags:
- ArmSoM
- CM5
- RK3576
- レトロアカチ
- デビアン
- Linux
- ブリドール
image: /assets/localized/figures/en/a7bbf7433fb6d2a619ef.webp
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

ディスプレイを接続し、RetroArch を開いて方向キーを押すと、ArmSoM CM5 が駆動する画面に懐かしいピクセルグラフィックスが現れます。このプロジェクトでは、ネイティブの Debian 12 デスクトップを動かす CM5 開発キットでレトロゲームのデモを構築しました。Falling、GBAtris、Snake を試し、再現したい開発者に向けてソースからのビルド手順を紹介します。

![フォールディング、GBAtrisとSnakeスクリーンショットがArmSoM CM5で撮影されました](/assets/localized/figures/en/a7bbf7433fb6d2a619ef.webp)

*右へ:落下、GBAtris、スネーク。 オリジナルスクリーンショットは、最も近い隣接したスケーリングで拡大し、ピクセルエッジを維持するためにコンポジットに配置されました。 合成寸法は、ゲームのレンダリング解像度ではありません。*

## CM5のデモを見る {#watch-the-cm5-demonstration}

<video controls playsinline preload="metadata" width="1080" height="1920" style="display:block;width:100%;height:auto;max-width:420px;aspect-ratio:9/16;margin:1.5rem auto;background:#101820" aria-label="ArmSoM CM5 RetroArch demonstration in English, portrait format">
  <source src="/assets/cm5-retroarch/retroarch-en-portrait.mp4" type="video/mp4">
  ブラウザは埋め込み動画をサポートしていません。
</video>

*英語のポートレートビデオ。 プレイヤーコントロールを使用して再生したり、フルスクリーンを入力することができます。*

デモはHDMIディスプレイとUSBキーボードを使用します。 フォールディング、GBAtrisとスネークはそれぞれNES、GBA、GBAのコンテンツを表現しています。 基本操作、キーボード制御、パユース、保存状態チェック

キャラクターを落下、回転、ブロックをGBAtrisで動かし、スネークの食に向けて煮込みます。 コンテンツ選択、ゲームプレイ、パユース、再開を1つの体験に繋げるのと同じフロントエンド。

この結果は、デモで使用したシステム、コア、コンテンツに限られます。すべてのゲームとの互換性を示すものでも、継続的なフレームレートや長期安定性の検証結果でもありません。

## RetroArchが異なるコアを接続する方法 {#how-retroarch-connects-different-cores}

RetroArchは、エミュレータ、ゲームエンジン、メディアプレーヤー用の共有インターフェイスを提供するオープンソースのクロスプラットフォームフロントエンドです。 異なるリブレットコアをロードして、対応するコンテンツを実行します。フロントエンドはメニュー、入力、オーディオ、ビデオの管理を行い、各コアがプラットフォームのエミュレーションまたはコンテンツ実行を処理する間です。 プレイヤーは、選択したコアでサポートされている保存状態などのゲームを選択し、制御を設定し、機能を使用することができます。

愛好家にとって、一般的なインターフェイスはゲームライブラリを整理しやすくなります。 開発者にとって、オープンソースとモジュラーコアは、Linuxデバイスに関するカスタマイズされたインタラクティブなエクスペリエンスを構築することができます。 このプロジェクトでは、RetroArch フロントエンドとNestopiaとmGBAコアを使用して、コミュニティソフトウェアをCM5開発キットに持ち込むことができます。

![アップストリームRetroArch READMEのXMBメニューイラスト](/assets/cm5-retroarch/retroarch-xmb-readme.webp)

※上流READMEのRetroArch XMBメニューイラストは、CM5デモのスクリーンショットではなく、イラストをアップしました。*

## 実践的なプロジェクトのためのコンパクトなモジュール {#a-compact-module-for-hands-on-projects}

ArmSoM CM5 は、Rockchip RK3576、メモリおよびオンボードストレージを 55 × 40 mm 計算モジュールに統合します。 キャリアボードでは、デスクトップゲーム開発キットとして活用できます。 独自のボタンを追加し、ディスプレイとエンクロージャーもミニチュアアーケードキャビネットや専用のインタラクティブターミナルなどのプロジェクトを開きます。

![ArmSoM CM5の計算モジュール プロダクト イメージ](/assets/cm5-retroarch/armsom-cm5-product.webp)

※ArmSoMの公式ドキュメントから製品イメージをご覧いただけます。 計算モジュールは、キャリアボード、電源、周辺機器が必要です。*

RK3576 は、それぞれ 2.2 GHz と 1.8 GHz の最大のクロック速度で、Cortex-A72 コアと 4 つの Cortex-A53 コアを 4 つ含んでいます。Mali-G52 MC3 GPU. [公式ArmSoM CM5製品文書](https://docs.armsom.org/armsom-cm5)と、該当する仕様のハードウェアリビジョンをコンサルティングします。

このプロジェクトは、HDMIディスプレイ出力とUSBキーボード入力でOpenGL ES 3.2グラフィックスパスを有効にしました。 ハードウェア仕様は開発の基盤を提供しますが、実際のゲームプレイはシステム、グラフィックドライバ、コア、コンテンツおよび構成によって異なります。 プロセッサ仕様は、単独で互換性を確立しません。

## プレイからソースの構築まで {#from-playing-to-building-from-source}

アプリケーションを試すのに、RetroArch 1.22.2 を CM5 のネイティブ Debian 12 環境で統一された上流ソースからコンパイルし、それをインストールして、Falling ran が検証しました。 Debianパッケージからテストされたコアが来た。

2つの検証スコープは区別しなければなりません。3つのゲームチェックでは、デモのランタイム結果が記述されています。上流ソースをビルドした後の実行チェックは、特にフォールディングをカバーしています。 後者は、すべてのコアやゲームに一般化されてはならない。

ビルドチュートリアルは、libretroのドキュメントリポジトリにいます。 開発者は、環境の準備、結果のコンパイルと検証、問題共有、コミュニティの改善をすることができます。

[ArmSoM CM5チュートリアルでビルレトロアーチをお読みください](https://github.com/libretro/docs/blob/master/docs/guides/armsom-cm5.md)

![ArmSoM CM5は、リバトロのドキュメントリポジトリでチュートリアルをビルドします](/assets/cm5-retroarch/github-cm5-tutorial.png)

*メディアパッケージに付属のチュートリアルスクリーンショット。 現在の指示についてはリンクされた文書を参照してください。*

![アップストリームRetroArchソースリポジトリ](/assets/cm5-retroarch/github-retroarch-source.png)

*RetroArchリポジトリは、実装の詳細、ビルド手順、プロジェクトの更新を提供します。*

## CM5プロジェクトを立ち上げる {#start-your-own-cm5-project}

同様のデモを作成するには、CM5開発キット、適切な電源、HDMIディスプレイ、USBキーボードで起動します。 チュートリアルを使用して基本的な環境を再現し、入力デバイス、コア、独自のインターフェイス設計ステップをステップバイステップで探索します。

- [ArmSoM CM5製品ページを見る](https://www.armsom.org/cm5)
- [ArmSoM CM5 ハードウェアとリソースの探索](https://docs.armsom.org/armsom-cm5)
- [CM5 のレトロアカチビルドチュートリアルをフォロー](https://github.com/libretro/docs/blob/master/docs/guides/armsom-cm5.md)
- [RetroArch のリポジトリを上流に訪問](https://github.com/libretro/RetroArch)
- [公式のLibretro文書をお読みください](https://docs.libretro.com/)
- [CM5 キャリアボード設計について](/ja/articles/019-cm5-carrier-production/)

オープンソースゲームをメインに展開しています。 ゲーム、コア、プロジェクトスクリーンショット、その他の素材は、使用時や配布時に尊重されなければならないそれぞれの所有権とライセンス条件を保持します。 本記事のランタイム結果は、このプロジェクトの記録から来ており、他のシステムイメージ、コアバージョン、商用ゲームとの互換性を約束しません。
