---
title: Works in a shell, fails at boot. Where does an Armbian service look for its config?
description: On an ArmSoM CM5 a program can load its camera settings from a terminal yet report ENOENT under systemd. Check the process working directory first.
excerpt: On an ArmSoM CM5 a program can load its camera settings from a terminal yet report ENOENT under systemd. Check the process working directory first.
translation_key: armbian-systemd-relative-config-path
slug: armbian-systemd-relative-config-path
lang: en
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
social_image_alt: One relative filename resolves to two paths depending on the launch directory.
---

## Recreate the successful launch

Suppose you enter `/opt/vision` before starting the binary. Opening `config/cam.ini` resolves to `/opt/vision/config/cam.ini`. An absolute executable path in the unit tells systemd where to find the program, leaving relative file access up to the program.

## Read the effective unit

Replace `vision.service` with your system unit. Inspect both the original unit and its drop-ins. With the usual root and no working directory configured, a system service starts in / and will try `/config/cam.ini`. The last command checks a live main process.

![One relative filename resolves to two paths depending on the launch directory.](/assets/engineering-notes-e-20261214/armbian-systemd-relative-config-path-en.webp)

*One relative filename resolves to two paths depending on the launch directory.*

```bash
systemctl cat vision.service
systemctl show vision.service -p User -p WorkingDirectory -p ExecStart
journalctl -b -u vision.service -n 20 --no-pager
pid=$(systemctl show -p MainPID --value vision.service)
if [ "$pid" -gt 0 ]; then
    readlink "/proc/$pid/cwd"
fi
```

If the worker has exited, MainPID is usually zero and the last check is skipped. Save the exact filename from the boot log. If the program changes directory after startup, the live cwd shows only the location at the time of inspection.

## Change one thing and cold boot

Pass the full configuration path if the program supports it. For a tree of relative assets, set `WorkingDirectory=/opt/vision` in `[Service]`. Reload the units, restart the service on a test board and repeat the boot test.

```ini
[Service]
WorkingDirectory=/opt/vision
```

**What if the working directory is correct?**

Check whether the service user can traverse each parent directory and whether the mount is ready. An `EACCES` message points toward permissions.

## References and further reading

- [ArmSoM CM5 · Product page](https://www.armsom.org/cm5) · [Hardware documentation](https://docs.armsom.org/armsom-cm5)
- [When a USB device appears after the data acquisition service has already started](/articles/pi-systemd-usb-arrival/)
- [systemd · WorkingDirectory](https://manpages.debian.org/trixie/systemd/systemd.exec.5.en.html)
- [Linux · proc_pid_cwd](https://manpages.debian.org/trixie/manpages/proc_pid_cwd.5.en.html)
