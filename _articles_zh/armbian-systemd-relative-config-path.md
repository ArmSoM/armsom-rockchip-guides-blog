---
title: Armbian 上手动运行正常，systemd 开机启动为什么找不到配置？
description: 在 ArmSoM CM5 上，程序从项目目录启动时能读到相对路径，交给系统服务后却报 ENOENT。先查进程的工作目录。
excerpt: 在 ArmSoM CM5 上，程序从项目目录启动时能读到相对路径，交给系统服务后却报 ENOENT。先查进程的工作目录。
translation_key: armbian-systemd-relative-config-path
slug: armbian-systemd-relative-config-path
lang: zh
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
social_image_alt: 同一个相对路径从两个工作目录解析到了不同文件。
---

## 还原一次成功启动

假设你先进入 `/opt/vision`，再启动程序。程序打开 `config/cam.ini` 时，完整路径就是 `/opt/vision/config/cam.ini`。把可执行文件写成绝对路径，只解决了 systemd 到哪里找程序的问题。

## 看实际生效的单元

把示例中的 `vision.service` 换成自己的系统服务名。检查主文件和覆盖配置。在没有额外根目录设置时，系统级服务默认从 / 开始，因而会尝试 `/config/cam.ini`。若进程还在，可用下方命令读取当前目录。

![同一个相对路径从两个工作目录解析到了不同文件。](/assets/engineering-notes-e-20261214/armbian-systemd-relative-config-path-en.webp)

*同一个相对路径从两个工作目录解析到了不同文件。*

```bash
systemctl cat vision.service
systemctl show vision.service -p User -p WorkingDirectory -p ExecStart
journalctl -b -u vision.service -n 20 --no-pager
pid=$(systemctl show -p MainPID --value vision.service)
if [ "$pid" -gt 0 ]; then
    readlink "/proc/$pid/cwd"
fi
```

如果进程已经退出，MainPID 通常为 0，最后的检查会跳过。此时保留本次启动日志里的完整文件名。若程序在启动后自行切换过目录，运行中的 cwd 只能说明读取它那一刻的位置。

## 只改一个条件再冷启动

若应用支持配置参数，优先传入完整路径。若程序还会读一组相对资源，可在服务的 `[Service]` 段指定 `WorkingDirectory=/opt/vision`。重新加载单元，在测试板上重启服务并复查开机日志。

```ini
[Service]
WorkingDirectory=/opt/vision
```

**工作目录正确仍然报错？**

确认服务用户能逐级进入父目录，配置文件所在的挂载点已就绪。若日志为 `EACCES`，应将权限单独查清。

## 技术资料与延伸阅读

- [ArmSoM CM5 · 产品页](https://www.armsom.org/cm5) · [硬件文档](https://docs.armsom.org/armsom-cm5)
- [树莓派采集服务换板后首次启动失败，USB 设备晚出现怎么办？](/zh/articles/pi-systemd-usb-arrival/)
- [systemd · WorkingDirectory](https://manpages.debian.org/trixie/systemd/systemd.exec.5.en.html)
- [Linux · proc_pid_cwd](https://manpages.debian.org/trixie/manpages/proc_pid_cwd.5.en.html)
