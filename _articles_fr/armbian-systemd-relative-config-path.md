---
title: Armbian sur CM5. Pourquoi systemd ne trouve-t-il pas le fichier de configuration au démarrage ?
description: Sur une ArmSoM CM5, si le logiciel lit ses réglages dans le terminal mais renvoie ENOENT comme service système, vérifiez son répertoire de travail.
excerpt: Sur une ArmSoM CM5, si le logiciel lit ses réglages dans le terminal mais renvoie ENOENT comme service système, vérifiez son répertoire de travail.
translation_key: armbian-systemd-relative-config-path
slug: armbian-systemd-relative-config-path
lang: fr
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
social_image_alt: Le même nom relatif mène à deux fichiers selon le répertoire de départ.
---

## Reproduire le lancement manuel

Après un passage dans `/opt/vision`, ouvrir `config/cam.ini` revient à lire `/opt/vision/config/cam.ini`. Le chemin absolu de l’exécutable dans l’unité indique seulement où trouver le programme.

## Lire la configuration effective

Remplacez `vision.service` par votre unité. Examinez aussi les surcharges. Avec la racine habituelle et sans répertoire imposé, un service système démarre dans / et tente donc `/config/cam.ini`. La dernière commande vérifie le processus principal encore actif.

![Le même nom relatif mène à deux fichiers selon le répertoire de départ.](/assets/engineering-notes-e-20261214/armbian-systemd-relative-config-path-en.webp)

*Le même nom relatif mène à deux fichiers selon le répertoire de départ.*

```bash
systemctl cat vision.service
systemctl show vision.service -p User -p WorkingDirectory -p ExecStart
journalctl -b -u vision.service -n 20 --no-pager
pid=$(systemctl show -p MainPID --value vision.service)
if [ "$pid" -gt 0 ]; then
    readlink "/proc/$pid/cwd"
fi
```

Après l’arrêt du processus, MainPID vaut généralement zéro et le dernier contrôle est ignoré. Gardez le nom exact du fichier dans le journal de démarrage. Si le programme change de dossier, cwd indique uniquement sa position au moment du contrôle.

## Changer un seul paramètre

Passez le chemin complet du fichier si le logiciel le permet. Pour plusieurs ressources relatives, définissez `WorkingDirectory=/opt/vision` dans `[Service]`. Rechargez les unités, relancez le service sur la carte de test, puis contrôlez le démarrage à froid.

```ini
[Service]
WorkingDirectory=/opt/vision
```

**Le répertoire est correct ?**

Vérifiez que le compte du service peut traverser chaque répertoire parent et que le volume est monté à temps. Une erreur `EACCES` oriente vers les permissions.

## Documentation et articles associés

- [ArmSoM CM5 · Page produit](https://www.armsom.org/cm5) · [Documentation matérielle](https://docs.armsom.org/armsom-cm5)
- [Que faire si le périphérique USB apparaît après le démarrage du service d’acquisition ?](/fr/articles/pi-systemd-usb-arrival/)
- [systemd · WorkingDirectory](https://manpages.debian.org/trixie/systemd/systemd.exec.5.en.html)
- [Linux · proc_pid_cwd](https://manpages.debian.org/trixie/manpages/proc_pid_cwd.5.en.html)
