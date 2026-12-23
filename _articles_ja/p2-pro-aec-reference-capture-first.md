---
title: P2 Pro で録音を先に始めると AEC の参照信号が無音になるのはなぜか
description: ALSA の録音と再生の開始順を入れ替え、長さの違う二つのテスト音を使って、クロック、再生ゲイン、チャンネル割り当てを確認します。
excerpt: ALSA の録音と再生の開始順を入れ替え、長さの違う二つのテスト音を使って、クロック、再生ゲイン、チャンネル割り当てを確認します。
translation_key: p2-pro-aec-reference-capture-first
slug: p2-pro-aec-reference-capture-first
lang: ja
date: '2026-12-23'
author: ArmSoM Editorial
category: media
products:
- P2 Pro
tags:
- RK3308B-S
- Linux
- ALSA
- AEC
- Audio
image: /assets/fae-engineering-20261223/p2-pro-aec-reference-capture-first-en.webp
social_image: /assets/fae-engineering-20261223/p2-pro-aec-reference-capture-first-en.webp
social_image_alt: 録音と再生は各 8 秒。参照信号に現れる二つの音の開始位置は、A では録音開始から約 5 秒と 7 秒、B では約 1 秒と 3 秒です。
---

音声端末が起動と同時に録音を始め、数秒後に案内音を再生します。マイクには案内音が入りますが、通話相手には強いエコーが聞こえます。再生を先に始めると症状が消えます。こうしたときは、**音響エコーキャンセラー（AEC）に渡す直前のマイク信号と再生参照信号を別々に確認します。** 録音を先に始めた場合だけ参照信号が消えるなら、フィルターの調整に入る前に、動作中のサンプリング周波数、クロック源、再生ゲインを比較します。

ここでは RK3308B-S 搭載の [ArmSoM P2 Pro](https://www.armsom.org/p2pro) を例にします。[ハードウェア資料](https://docs.armsom.org/armsom-p2pro)には 40 ピンヘッダーの MIC、PDM/I²S、ライン出力が記載されています。以下の手順は、アナログ出力の分岐信号または再生データのデジタルコピーを録音チャンネルに戻す経路が実装済みであることが前提です。マイクとスピーカーを接続するだけでは独立した参照信号は得られません。Rockchip の資料は Linux 4.19、5.10、6.1 が対象です。全二重動作に対応した ALSA、読み取り可能な PCM 状態ファイル、Bash、alsa-utils、diff、Python 3 を用意します。

## 1. 参照信号が入るチャンネルを特定する

回路図とドライバー設定で、マイクと再生信号の分岐点から録音チャンネルまでの経路をたどります。再生停止中にマイクへ話しかけても、デジタル参照チャンネルには声が入らないはずです。再生中は空気を伝わったテスト音もマイクに入るので、波形が似ているだけでは判別できません。

```bash
uname -r
cat /proc/asound/cards
arecord -l
aplay -l
```

例では 48 kHz、S16_LE、再生 2 チャンネル、録音 4 チャンネルを使います。実機の構成に合わせてください。複数の DAI を使う場合、`capture,channel-mapping = <2 2>` の合計は 4 チャンネルですが、この記述だけでは参照チャンネルの番号は決まりません。`Channels count non available` と表示されたら、先にチャンネル数とドライバーの制約を確認します。

## 2. 同じファイルで開始順だけを変える

空のディレクトリで 8 秒間のステレオ PCM を生成します。3 秒の位置から 1 秒間、5 秒の位置から 0.5 秒間、1 kHz の音を出します。ピーク値は 2048 で、約 −24 dBFS です。小さな音量から始めてクリッピングがないことを確認し、以降は音量と経路を固定します。

```bash
python3 - <<'PY'
import math, struct
fs = 48000
with open("probe.raw", "wb") as f:
    for n in range(8 * fs):
        t = n / fs
        on = 3 <= t < 4 or 5 <= t < 5.5
        phi = 2 * math.pi * 1000 * t
        v = round(2048 * math.sin(phi)) if on else 0
        f.write(struct.pack("<hh", v, v))
PY
```

![録音と再生は各 8 秒。参照信号に現れる二つの音の開始位置は、A では録音開始から約 5 秒と 7 秒、B では約 1 秒と 3 秒です。](/assets/fae-engineering-20261223/p2-pro-aec-reference-capture-first-en.webp)

*上の時間軸は各試行で最初のストリームが起動した時点を基準にしています。緑の帯の中は録音開始からの時刻です。薄緑の部分は機器の遅延を含まない予想位置です。*

次のコードを `ab.sh` に保存します。`C,D` は録音側のカード番号とデバイス番号、`P,Q` は再生側の番号、`N` は録音チャンネル数です。値を変更して `bash ab.sh` を実行します。`hw:` を直接開くため、指定した条件にハードウェアが対応し、他のアプリがデバイスを使用していないことを確認してください。症状が出るアプリを停止する前に動作時のパラメーターを控えると、周波数を固定した試験と比較できます。

```bash
set -eu
C=0 D=0
P=0 Q=0
N=4
record() {
  arecord -D "hw:$C,$D" -t raw -f S16_LE -r 48000 \
    -c "$N" -d 8 "$1.raw"
}
play() {
  aplay -D "hw:$P,$Q" -t raw -f S16_LE -r 48000 \
    -c 2 probe.raw
}
run() {
  if [ "$1" = A ]; then
    record A & a=$!
    sleep 2
    play & b=$!
  else
    play & a=$!
    sleep 2
    record B & b=$!
  fi
  sleep 3.4
  for p in /proc/asound/card"$C"/pcm"$D"c/sub* \
           /proc/asound/card"$P"/pcm"$Q"p/sub*; do
    echo "$p"
    cat "$p/status" "$p/hw_params"
  done > "$1.pcm"
  amixer -c "$P" contents > "$1.mix"
  wait "$a"
  wait "$b"
}
run A
sleep 2
run B
cat A.pcm B.pcm
diff -u A.mix B.mix || test "$?" -eq 1
```

各試行で録音の生データ、PCM の動作条件、再生側ミキサーの状態を保存します。`A.pcm` と `B.pcm` から、録音側（`c`）と再生側（`p`）が同時に `RUNNING` になっている箇所を探し、`rate`、`format`、`channels` を照合します。`closed` しかない場合、xrun が出た場合、コマンドが失敗した場合は、原因を解消してからやり直します。

## 3. 録音のどこに長い音と短い音が入るか

二つのストリームが重なる時間は約 6 秒です。A は録音が 2 秒先行するため、録音開始から 2 + 3 = 5 秒と 7 秒付近で音が始まります。B は再生が 2 秒先行するので、約 1 秒と 3 秒が目安です。起動処理やバッファーによるずれもあります。両ファイルの 1 秒地点だけを比べると、A の正常な無音区間を信号欠落と誤認します。

次のコードはチャンネルごとに 0.25 秒間の絶対値の最大値を出力します。先頭行の `4` を `N` の値に合わせます。4 チャンネルのファイルサイズは 48,000 × 8 × 4 × 2 = 3,072,000 バイトです。サイズで確認できるのはデータ量だけです。

```bash
python3 - 4 <<'PY'
from array import array
from pathlib import Path
import sys
nc, step = int(sys.argv[1]), 12000
for name in ("A.raw", "B.raw"):
    x = array("h")
    x.frombytes(Path(name).read_bytes())
    if sys.byteorder != "little":
        x.byteswap()
    if len(x) != 8 * 48000 * nc:
        raise SystemExit("Check size: " + name)
    for ch in range(nc):
        s = x[ch::nc]
        peaks = []
        for k in range(0, len(s), step):
            chunk = s[k:k+step]
            peaks.append(max(map(abs, chunk)))
        print(name, "ch", ch + 1, *peaks)
PY
```

各行のチャンネル番号の後に 32 個の値が並びます。先頭を 1 番目とすると、理想的なデジタル参照信号では A の 21–24 番目と 29–30 番目、B の 5–8 番目と 13–14 番目が大きくなります。アナログ経路ではノイズフロアを超える長短二つの区間を探します。ゼロ以外の値が出ただけでは判定できません。

## 4. 結果から次の確認箇所を絞る

| 結果 | 確認箇所 |
|---|---|
| A のみ無音 | クロック |
| 音量が違う | 再生ゲイン |
| 両方無音 | 参照経路 |
| エコーが残る | AEC 入力 |

**マイクは正常で A だけ参照が消える場合。** I²S クロックを共有しているなら、後から開いたストリームが周波数を切り替えていないか確認します。ハードウェア側の周波数をそろえ、必要な変換は上位層で行います。表示値が同じでもクロック源が共通とは限りません。

**再生ゲインが異なる場合。** 二つの `.mix` ファイルで再生スイッチとゲインを比較します。アナログ分岐ではレベル不足も考えられます。クリッピングしない同じゲインで再試験します。

**両方で参照が消える場合。** 選んだ出力に音が届いているか確認し、チャンネル順、アナログの分岐点、デジタルループバックの設定を調べます。

**両方に長短の音があるのにエコーが残る場合。** アプリ内の AEC 入力で再度記録し、ミキシング、リサンプリング、参照遅延、長時間のドリフトを確認します。

**経路の確認方法**として、各順序を 3 回ずつ繰り返すことを推奨します。毎回参照チャンネルに二つの音が現れ、マイクが独立して動作し、オーバーランやアンダーランが発生しないことを確認します。その後、実際の音声で片方だけが話す場合と双方が同時に話す場合のエコー抑制を評価します。

## 5. 参考資料と追加の試験

- Rockchip, *Rockchip\_Developer\_Guide\_AEC\_Audio\_CN*, V1.0.0 (2026-05-06)、1、3–4、7、12、27–28 ページ。特に第 4.2–4.4 節。
- [Linux の ALSA 状態ファイル](https://docs.kernel.org/sound/designs/procfile.html) · [arecord と aplay のオプション](https://manpages.debian.org/bookworm/alsa-utils/arecord.1.en.html)
- [P2 Pro のマイク割り当て](/ja/articles/p2pro-alsa-input-channel-map/) · [二つのマーカーを使ったドリフト測定](/ja/articles/p2-pro-audio-clock-drift-two-markers/) · [ゲイン校正と VQE 調整](/ja/articles/rockchip-audio-algorithm-effect-tuning/)
