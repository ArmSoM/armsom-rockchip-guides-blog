---
title: Armbian の端末では動くのに systemd から起動すると設定が見つからない
description: ArmSoM CM5 でカメラの設定が手動起動時にだけ読めて、システムサービスで ENOENT が出るなら、最初に作業ディレクトリを確認します。
excerpt: ArmSoM CM5 でカメラの設定が手動起動時にだけ読めて、システムサービスで ENOENT が出るなら、最初に作業ディレクトリを確認します。
translation_key: armbian-systemd-relative-config-path
slug: armbian-systemd-relative-config-path
lang: ja
date: '2026-12-14'
author: ArmSoM Editorial
category: linux
products:
- CM5
tags:
- Armbian
- systemd
- CM5
image: /assets/engineering-notes-e-20261214/armbian-systemd-relative-config-path-en.webp
social_image: /assets/engineering-notes-e-20261214/armbian-systemd-relative-config-path-en.webp
social_image_alt: 同じ相対パスでも起動位置によって参照先が変わります。
---

## 成功した起動を再現する

`/opt/vision` に移動してから起動すると、`config/cam.ini` は `/opt/vision/config/cam.ini` を指します。実行ファイルの絶対パスを指定しても、設定ファイルの基準位置は別に決まります。

## 有効なユニットを読む

`vision.service` を実際のサービス名に替え、元のユニットと追加設定を確認します。通常のルートで作業ディレクトリの指定がなければ、システムサービスは / で起動し、`/config/cam.ini` を探します。末尾のコマンドで稼働中の主プロセスを確認できます。

![同じ相対パスでも起動位置によって参照先が変わります。](/assets/engineering-notes-e-20261214/armbian-systemd-relative-config-path-en.webp)

*同じ相対パスでも起動位置によって参照先が変わります。*

```bash
systemctl cat vision.service
systemctl show vision.service -p User -p WorkingDirectory -p ExecStart
journalctl -b -u vision.service -n 20 --no-pager
pid=$(systemctl show -p MainPID --value vision.service)
if [ "$pid" -gt 0 ]; then
    readlink "/proc/$pid/cwd"
fi
```

終了後は通常 MainPID が 0 になり、最後の確認はスキップされます。起動ログにあるファイル名を保存してください。アプリがディレクトリを変更する場合、cwd が示すのは確認時点の場所です。

## 一つだけ変更して再起動する

設定ファイルを絶対パスで渡すか、相対パスの資材が多ければ `[Service]` に `WorkingDirectory=/opt/vision` を設定します。ユニットを再読み込みして試験機でサービスを再起動し、電源投入時にも確認します。

```ini
[Service]
WorkingDirectory=/opt/vision
```

**作業ディレクトリが合っている場合は？**

サービスのユーザーが各親ディレクトリを通れるか、マウントが間に合うかを調べます。`EACCES` なら権限を確認します。

## 技術資料と関連記事

- [ArmSoM CM5 · 製品情報](https://www.armsom.org/cm5) · [ハードウェア資料](https://docs.armsom.org/armsom-cm5)
- [データ収集サービスの起動に USB 機器の認識が間に合わないとき](/ja/articles/pi-systemd-usb-arrival/)
- [systemd · WorkingDirectory](https://manpages.debian.org/trixie/systemd/systemd.exec.5.en.html)
- [Linux · proc_pid_cwd](https://manpages.debian.org/trixie/manpages/proc_pid_cwd.5.en.html)
